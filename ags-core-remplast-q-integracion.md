# Paquete de Integración: AGs-Core v3.6.1 ↔ REMPLAST-Q (DOC-000 Rev. D)

Este documento reúne el código listo para copiar en el repositorio **AGs-Core v3.6.1** (`app/agents/physics_tools.py`, `projects.json` y `tests/`) para supervisar la planta piloto **REMPLAST-Q (5,0 m³/h)** bajo arquitectura estricta de **Nivel 3/4 (asesoría y auditoría fuera del lazo de control)**. Ninguna función de este paquete puede abrir o cerrar válvulas reales ni rearmar enclavamientos de Clase S en el **PLC Siemens S7-1200**.

---

## 1. Ficha de Proyecto para `projects.json`

Insertar el siguiente bloque en el manifiesto `projects.json` de **AGs-Core v3.6.1** para registrar la herramienta determinista `tool_remplast_q` y confinar `maestro_cuantico` exclusivamente a comparativas fuera de línea (Anexo 16):

```json
{
  "id": "remplast-q",
  "name": "REMPLAST-Q (Planta Piloto Microplásticos 5 m³/h)",
  "version": "DOC-000 Rev. D",
  "category": "Ingeniería Ambiental / Control Industrial",
  "author": "Lázaro López Paz",
  "license": "MIT / CC-BY-4.0",
  "physics_tool": "tool_remplast_q",
  "safety_policy": {
    "plc_exclusive_authority": true,
    "remote_actuation_allowed": false,
    "remote_class_s_reset_allowed": false,
    "quantum_in_control_loop": false,
    "quantum_scope": "Anexo 16 offline comparison only"
  },
  "agents": {
    "deterministic_tool": "tool_remplast_q",
    "llm_advisory": ["gemini_reviewer", "subagent_analitica_blancos", "subagent_fat_sat"],
    "offline_quantum_benchmark": "maestro_cuantico (Anexo 16, sin autoridad en planta)"
  },
  "go_no_go_gates": ["GO-0", "GO-1", "GO-2", "GO-3", "GO-4", "CIERRE"]
}
```

---

## 2. Módulo Determinista `tool_remplast_q` para `app/agents/physics_tools.py`

Este módulo implementa la corrección de presión transmembrana (**TMP media axial**), la matriz de enclavamientos **INTK-001 Rev. B** (con *watchdog* **I-12** y bloqueo secuencial **anti-Cl₂**), el cierre de balance de masa del biorreactor **R-501** y el cálculo del **KPI O1** con anulación automática de campañas cuando el blanco supera el 20 % de la señal del permeado.

```python
from __future__ import annotations
from dataclasses import dataclass
from typing import Dict, List, Any


@dataclass(frozen=True)
class InterlockInput:
    pt301_bar: float
    pt302_bar: float
    pt303_bar: float
    le101_pct: float
    le401_pct: float
    ae301_ntu: float
    te501_c: float
    ae501_ph: float
    seta_nc: bool = True
    power_ok: bool = True
    heartbeat_ok: bool = True
    wd_toggle_ok: bool = True
    ys201_nc: bool = True
    v401_closed_fb: bool = True
    v303_closed: bool = True
    cip_req: bool = False
    acid_cip_req: bool = False
    rinse_after_naocl_s: float = 360.0
    run_cmd: bool = True
    optic_key: bool = True


def calcular_tmp_corregida(pt301_bar: float, pt302_bar: float, pt303_bar: float) -> Dict[str, float]:
    tmp_corregida = ((pt301_bar + pt302_bar) * 0.5) - pt303_bar
    tmp_antigua = pt301_bar - pt303_bar
    dp_axial = pt301_bar - pt302_bar
    return {
        "tmp_corregida_bar": round(tmp_corregida, 4),
        "tmp_antigua_bar": round(tmp_antigua, 4),
        "dp_axial_bar": round(dp_axial, 4),
        "sobreestimacion_evitada_bar": round(tmp_antigua - tmp_corregida, 4),
    }


def evaluar_interlocks_intk001_rev_b(inp: InterlockInput) -> Dict[str, Any]:
    tmp_data = calcular_tmp_corregida(inp.pt301_bar, inp.pt302_bar, inp.pt303_bar)
    tmp = tmp_data["tmp_corregida_bar"]

    i01 = inp.le101_pct <= 15.0
    i02_hh = tmp >= 1.30
    i04 = not inp.ys201_nc
    i06 = (not inp.seta_nc) or (not inp.power_ok)
    i07 = not inp.heartbeat_ok
    i08 = inp.le401_pct >= 92.0
    i09_block = inp.cip_req and not (inp.v401_closed_fb and inp.v303_closed)
    i12 = not inp.wd_toggle_ok
    cl2_block = inp.acid_cip_req and (inp.rinse_after_naocl_s < 300.0)

    battery_trip = i06 or i07 or i12
    v101_open = (not battery_trip) and (not i01) and inp.run_cmd and (not inp.cip_req)
    v401_open = (not battery_trip) and (not i09_block) and inp.run_cmd and (not inp.cip_req)
    v601_open = inp.cip_req and inp.v401_closed_fb and (not battery_trip) and (not cl2_block)
    p101_en = v101_open and (not i02_hh) and (not i08)
    laser_en = (not i04) and (not battery_trip) and inp.optic_key

    return {
        **tmp_data,
        "battery_trip": battery_trip,
        "cl2_block": cl2_block,
        "i09_block": i09_block,
        "v101_open": v101_open,
        "v401_open": v401_open,
        "v601_open": v601_open,
        "p101_en": p101_en,
        "laser_en": laser_en,
    }


def evaluar_balance_r501(
    masa_pet_g: float,
    tpa_mmol: float,
    mhet_mmol: float,
    bhet_mmol: float,
    eg_mmol: float,
    abiotico_mmol: float = 0.42,
    xc_cristalinidad: float = 0.25,
) -> Dict[str, Any]:
    m_ru = 192.17
    n_pet0_mmol = (masa_pet_g / m_ru) * 1000.0
    n_amorfo_mmol = n_pet0_mmol * (1.0 - xc_cristalinidad)
    arom_total = tpa_mmol + mhet_mmol + bhet_mmol
    conv_bruta_pct = (arom_total / n_pet0_mmol) * 100.0
    conv_neta_pct = ((arom_total - abiotico_mmol) / n_pet0_mmol) * 100.0
    cierre_bm_pct = (eg_mmol / arom_total) * 100.0 if arom_total > 0 else 0.0
    valido_bm = 85.0 <= cierre_bm_pct <= 115.0

    return {
        "n_pet0_mmol": round(n_pet0_mmol, 2),
        "n_amorfo_mmol": round(n_amorfo_mmol, 2),
        "conv_bruta_pct": round(conv_bruta_pct, 2),
        "conv_neta_pct": round(conv_neta_pct, 2),
        "cierre_balance_masa_pct": round(cierre_bm_pct, 2),
        "balance_valido_85_115": valido_bm,
        "cumple_meta_50pct": conv_neta_pct >= 50.0 and valido_bm,
    }


def evaluar_kpi_o1_y_blancos(pares: List[Dict[str, float]]) -> Dict[str, Any]:
    validos = []
    anulados = 0
    for p in pares:
        ratio_blanco = (p["blanco_mp_l"] / p["perm_mp_l"]) if p["perm_mp_l"] > 0 else (1.0 if p["blanco_mp_l"] > 0 else 0.0)
        if ratio_blanco > 0.20:
            anulados += 1
        else:
            validos.append(p)

    if not validos:
        return {"pares_validos": 0, "pares_anulados": anulados, "cumple_o1": False}

    mean_alim = sum(p["alim_mp_l"] for p in validos) / len(validos)
    mean_perm = sum(p["perm_mp_l"] for p in validos) / len(validos)
    eta_pct = (1.0 - (mean_perm / mean_alim)) * 100.0 if mean_alim > 0 else 0.0
    return {
        "pares_validos": len(validos),
        "pares_anulados": anulados,
        "media_alim_mp_l": round(mean_alim, 2),
        "media_perm_mp_l": round(mean_perm, 2),
        "reduccion_o1_pct": round(eta_pct, 2),
        "cumple_min_48_pares": len(validos) >= 48,
        "cumple_o1_90pct": eta_pct >= 90.0 and len(validos) >= 48,
    }


def tool_remplast_q(action: str = "resumen", payload: Dict[str, Any] | None = None) -> Dict[str, Any]:
    payload = payload or {}
    if action == "tmp":
        return calcular_tmp_corregida(payload.get("pt301", 1.45), payload.get("pt302", 1.05), payload.get("pt303", 0.25))
    if action == "interlocks":
        return evaluar_interlocks_intk001_rev_b(InterlockInput(**payload))
    if action == "r501":
        return evaluar_balance_r501(**payload)
    if action == "kpi_o1":
        return evaluar_kpi_o1_y_blancos(payload.get("pares", []))
    return {
        "proyecto": "REMPLAST-Q",
        "revision": "DOC-000 Rev. D",
        "capacidad_m3_h": 5.0,
        "presupuesto_completo_keur": 418.0,
        "autoridad_actuadores": "PLC Siemens S7-1200 (exclusiva)",
        "capa_cuantica": "Fuera de ruta critica (Anexo 16 offline)",
    }
```

---

## 3. Contrato de Orquestación Segura (`app/agents/orchestration.py`)

Para enlazar **REMPLAST-Q** con el flujo de `AGs-Core v3.6.1` (y con el *autopilot* cada 20 minutos en `scripts/build_app_reports.py --apps-only`), la orquestación debe aplicar cuatro reglas de aislamiento:

1. **Solo lectura sobre campo:** `tool_remplast_q` recibe lecturas del historiador SCADA o de las hojas de campaña y devuelve diagnósticos, balances y estado de puertas `GO/NO-GO`, sin emitir comandos hacia Modbus/TCP ni OPC-UA.
2. **Separación de datos:** Los registros de auditoría se guardan en su base SQLite independiente (`data/remplast_q.db`) sin mezclarse con otras aplicaciones.
3. **Confinamiento del agente cuántico (`maestro_cuantico`):** Solo puede invocarse sobre instancias históricas cerradas (Anexo 16) para comparar coste energético (`kWh/m³`) frente al solver clásico exacto; el resultado verificado en simulación muestra que la búsqueda exacta clásica resuelve los 4096 estados de 24 h en **24,21 ms** con un óptimo de **0,090 kWh/m³**.
4. **Control de ejecución en servidor local:** La activación continua de FastAPI (`8000`), Streamlit (`8501`) y el *autopilot* se realiza exclusivamente en tu equipo mediante `scripts/recuperar_todo.sh`.

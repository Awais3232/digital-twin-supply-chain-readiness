from dataclasses import dataclass, field
from typing import Dict, List, Tuple


@dataclass(frozen=True)
class ProcessUnit:
    unit_id: str
    unit_type: str  # e.g., "CSTR", "DistillationColumn", "HeatExchanger"
    temp_bounds_c: Tuple[float, float]
    pressure_bounds_bar: Tuple[float, float]
    emission_factor_kg_co2e_per_gj: float = 56.1


@dataclass
class KnowledgeGraphTwin:
    units: Dict[str, ProcessUnit] = field(default_factory=dict)
    edges: List[Tuple[str, str, str]] = field(default_factory=list)  # (src, relation, dst)

    def add_unit(self, unit: ProcessUnit) -> None:
        self.units[unit.unit_id] = unit

    def connect(self, src_id: str, relation: str, dst_id: str) -> None:
        if src_id not in self.units or dst_id not in self.units:
            raise KeyError("Both source and target units must exist in the graph.")
        self.edges.append((src_id, relation, dst_id))

    def validate_state(self, unit_id: str, temp_c: float, pressure_bar: float) -> List[str]:
        unit = self.units[unit_id]
        violations = []
        lo_t, hi_t = unit.temp_bounds_c
        lo_p, hi_p = unit.pressure_bounds_bar
        if not (lo_t <= temp_c <= hi_t):
            violations.append(f"TEMP_OUT_OF_BOUNDS:{temp_c}C not in [{lo_t},{hi_t}]")
        if not (lo_p <= pressure_bar <= hi_p):
            violations.append(f"PRESSURE_OUT_OF_BOUNDS:{pressure_bar}bar not in [{lo_p},{hi_p}]")
        return violations

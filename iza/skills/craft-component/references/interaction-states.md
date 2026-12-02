# Canonical interaction states

| State | Typical trigger | Spec must answer |
|-------|-----------------|------------------|
| default | At rest | Baseline hierarchy |
| hover | Pointer over | Does not replace focus ring |
| focus | Keyboard / programmatic | Visible indicator, order |
| active | Press / hold | vs loading distinction |
| disabled | Permission / form rules | Not interactive, not loading |
| loading | Async in flight | Prevent double action |
| error | Validation / server fail | Recovery action |
| empty | No value / no results | Zero-data copy + CTA |

Mark N/A only when structurally impossible (document why).

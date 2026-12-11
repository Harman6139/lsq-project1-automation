# Data Validation Notes

Sample: 2017-01 to 2026-11
Observations: 119

Nov 2026 checks:
- Data source: Spartan monthly performance PDF
- Source file: data/LSQ_latest_spartan.pdf
- Simulation: False
- Source months still marked as estimates: 2026-11
- S&P 500 TR source return: -3.001629%
- S&P 500 TR Yahoo exact return: -3.0016289876211633
- NVIDIA source return: -25.454451%
- NVIDIA Yahoo exact return: -25.454451217881914

The S&P 500 TR benchmark uses ^SP500TR because the paper's benchmark return includes dividend reinvestment.
Market returns use the last trading day's adjusted close for each calendar month.
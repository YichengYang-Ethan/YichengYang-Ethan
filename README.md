## Yicheng (Ethan) Yang

**CS + Statistics + Economics @ UIUC (4.0 GPA) · Quantitative Finance Research · GSoC 2026 @ PyMC · Founder, [Prediction@Illinois](https://prediction-illinois.github.io/)**

[Site](https://yichengyang-ethan.github.io/) · [Google Scholar](https://scholar.google.com/citations?user=R1-VY4wAAAAJ&hl=en) · [SSRN](https://ssrn.com/abstract=6468338) · [LinkedIn](https://linkedin.com/in/ethan85) · [yy85@illinois.edu](mailto:yy85@illinois.edu)

**Research**: *Pricing Prediction Markets: Incomplete Markets, Selection Rules, and Calibration Wedges*. Sole author, under review at *Quantitative Finance*, presented at RBFC 2026 (VU Amsterdam). The paper asks which pricing measure a market selects when an event contract cannot be hedged, and tests the answer on 291,309 resolved contracts from six platforms. [Summary](https://yichengyang-ethan.github.io/research) · [Paper](https://ssrn.com/abstract=6468338)

**Kalshi Midterms Research Grant (2026)**: selected, in a program of up to $1 million in total for up to 50 projects. The project studies shared risk and election-night repricing in the 2026 midterms. [Work in progress](https://yichengyang-ethan.github.io/research#midterms)

**Experience**: Quantitative Research Intern at Square Kettle, a Chicago trading firm (summer 2026) · Undergraduate Research Assistant at U Lab, UIUC CS

**Open source**: GSoC 2026 @ PyMC (Streaming Variational Inference) — out-of-core `DataLoader` for minibatch ADVI, [shipped in pymc-extras v0.15.0](https://github.com/pymc-devs/pymc-extras/pull/698) · [out-of-core minibatch ADVI on a financial tick stream](https://github.com/pymc-devs/pymc-examples/pull/892) · merged fixes to [PyMC #882](https://github.com/pymc-devs/pymc-examples/pull/882) · fix merged in [CVXPY #3256](https://github.com/cvxpy/cvxpy/pull/3256)

---

#### Projects

| Project | Description |
|---------|-------------|
| [oracle3](https://github.com/YichengYang-Ethan/oracle3-prediction-market-agent) | Open-source quantitative trading engine for prediction markets. It finds the cheapest super-replicating basket across related event contracts, net of fees. A machine-learning layer trained on 349K resolved contracts improved the out-of-sample Brier score by 5.5% over market prices. On [PyPI](https://pypi.org/project/oracle3/) and the official MCP Registry; listed in awesome-quant. |
| [prediction-market-pricing](https://github.com/YichengYang-Ethan/prediction-market-pricing) | Code and results for the paper: Wang-transform maximum likelihood by platform, contract type and time to resolution |
| [fed-basis-backtest](https://github.com/YichengYang-Ethan/fed-basis-backtest) | FOMC relative value: fed funds futures matched with prediction-market contracts on the same rate decision, with execution, funding and rate-drift costs. A Prediction@Illinois project |
| [cme-ladder-price-discovery](https://github.com/YichengYang-Ethan/cme-ladder-price-discovery) | Which contract on a CME size ladder finds the price first: MDP 3.0 decoder, order-book builder and VECM code |
| [cvxpy-finance](https://github.com/YichengYang-Ethan/cvxpy-finance) | Convex portfolio-optimization cookbook: DPP-compliant mean-variance with transaction costs, Spinu risk parity (exponential cone), and Black-Litterman |
| [Coinjure](https://github.com/ulab-uiuc/prediction-market-cli) | Open-source platform for LLM agents trading prediction markets, from UIUC's U Lab. Co-author; built the Kalshi market-data and execution adapters |

---

**Tech**: Python, C++, R, SQL, MATLAB, Java · PyTorch, PyMC, CVXPY, NumPy, SciPy, pandas · asyncio, WebSocket, Docker, Linux

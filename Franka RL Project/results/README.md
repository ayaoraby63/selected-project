# Results

| Folder | Contents |
| --- | --- |
| [`current/`](current/) | Formal run output. GitHub includes the completed 300,000-step TD3 agent, checkpoint, evaluation traces, curriculum and training logs, and validation results. MATLAB also writes new run artifacts here. Git ignores new, untracked outputs in this folder. |
| [validation/](validation/) | Saved implementation checks, including the 20-test result and the robot visualization, code analysis and training smoke-test logs. |
| [diagnostics/](diagnostics/) | Calibration runs, frozen pilot policies and their validation results. Raw calibration logs are in `diagnostics/logs/`. Early TD3 console logs and a partial progress file are in `diagnostics/early_training/`. |
| [historical/](historical/) | Earlier TD3 agents and their evaluations. These used 16 observations and are incompatible with the current environment's 24 observations. |

The accepted pilot evidence is in `diagnostics/td3_curriculum_pilot_e/` and
`diagnostics/ddpg_v3_pilot/`. Each includes an independent maximum-speed validation
folder. For budgets, settings and results, see the
[calibration report](../docs/CALIBRATION_REPORT.md).

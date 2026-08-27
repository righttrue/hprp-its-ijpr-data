# Gate 2-D architecture comparison

Gate D0 has passed, and the final hash-bound protocol is frozen. Performance
execution was performed from the committed pre-execution checkpoint and is
complete.

- `PROTOCOL_DRAFT.json` preserves the reviewed design proposal.
- `PROTOCOL.json` is the final execution-authorised protocol.
- `GATE_D0_RESULT.md` and `validation/gate_d0/gate_d0_summary.json` contain the
  comparator audits.
- `PRE_EXECUTION_MANIFEST.json` verifies all code/data/protocol hashes and the
  two-scenario smoke run.
- `run_gate2d.py` executes 1,215 resumable performance tasks with 20 workers.
- `analyze_gate2d.py` performs the prespecified paired cluster-bootstrap analysis.
- `GATE2D_RESULT.md` and `gate2d_summary.json` report the completed tested-grid
  comparison.

The performance command, run from this directory after the pre-execution commit,
is:

```powershell
python run_gate2d.py --workers 20
```

Do not change any hash-bound implementation file after `PROTOCOL.json` is
created. Any such change requires Gate D0, protocol freeze, data preparation,
smoke verification, and the pre-execution commit to be repeated.

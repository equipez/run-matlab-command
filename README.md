# equipez/run-matlab-command

Run MATLAB scripts, functions or statements in GitHub Actions on Linux, macOS or Windows x64.
Use an optional time limit for stress tests where running without failure for a
specified period counts as success.

## Requirements

- Install and license MATLAB first, for example with
  [matlab-actions/setup-matlab](https://github.com/matlab-actions/setup-matlab).
- Use Bash on Linux x86-64 or macOS (Intel or Apple silicon), or Git for
  Windows Bash on Windows x64.
- Provide MathWorks' `run-matlab-command` on `PATH` or allow the action to
  download it using `curl`.
- Timed runs require Python 3.8 or later with only the standard library.
  Use `python3` on Linux and macOS, or native `python` on Windows.

## Usage

### Run until completion

```yaml
- name: Run MATLAB tests
  uses: equipez/run-matlab-command@v3.1
  with:
    working-directory: matlab/tests
    command: |
      disp(version);
      results = runtests;
      assertSuccess(results);
```

### Treat a time limit as success

```yaml
- name: Run a MATLAB stress test
  id: stress
  uses: equipez/run-matlab-command@v3.1
  with:
    timelimit: 45m
    kill-after: 30s
    command: |
      disp("Starting stress test");
      my_stress_test();

- name: Report the result
  if: always()
  env:
    TIMED_OUT: ${{ steps.stress.outputs.timed_out }}
    EXIT_CODE: ${{ steps.stress.outputs.exit_code }}
  shell: bash
  run: echo "timed_out=$TIMED_OUT exit_code=$EXIT_CODE"
```

## How v3 works

The action writes the commands to a separate `.m` file in the selected working
directory and launches MATLAB there. Relative paths in the commands resolve
from that directory.

With an empty `timelimit`, the action invokes the launcher directly. With a
limit, it delegates to [equipez/run-bash-command@v3.1](https://github.com/equipez/run-bash-command/tree/v3.1).
The shared Python timer avoids installing Homebrew coreutils on macOS.

On Windows, the action finds or downloads `run-matlab-command.exe` for `win64`.
For timed runs, the timer places Git Bash, the launcher and their descendants in
a Windows Job Object. `TERM` and `INT` request Ctrl+Break. If delivery fails, the
timer stops the job immediately. Use `KILL` to skip the grace period.

Reaching the action's deadline succeeds, even if the timer must forcibly stop
MATLAB. A launcher that exits with a nonzero status before the deadline
fails the step, including when its exit code is `124`. The timer includes MATLAB
startup. Leave time for setup and cleanup within GitHub's overall job limit.

## Inputs

| Name | Default | Description |
|---|---|---|
| `command` | Required | One or more lines of MATLAB code. |
| `timelimit` | Empty | Optional duration, for example `300s`, `45m` or `2h`. |
| `working-directory` | Workspace | Existing directory for the script and MATLAB process. |
| `install-run-matlab-command` | `true` | Download the MathWorks launcher if missing from `PATH`. |
| `signal` | `TERM` | Initial signal at the deadline. On Windows use `TERM`, `INT` or `KILL`. |
| `kill-after` | `30s` | Delay before forcibly stopping remaining processes. Zero disables escalation. |
| `quiet` | `false` | Suppress timer messages while preserving MATLAB output. |

## Outputs

| Name | Description |
|---|---|
| `timed_out` | `true` only when the action's own deadline was reached. |
| `exit_code` | Launcher exit status, or `124` on timeout. Use `timed_out` to distinguish the two cases. |
| `run_matlab_command_path` | Resolved path to the MathWorks launcher. |
| `script_path` | Absolute path to the generated MATLAB script. |

## MathWorks launcher

The [MathWorks launcher](https://github.com/matlab-actions/run-command/issues/53#issuecomment-3935660870)
is undocumented and may change. Its download URL uses `v2` because the launcher
has its own versioning, independent of this action's version.

For an alternative that uses a MATLAB batch licensing token, see
[matlab-batch](https://github.com/mathworks-ref-arch/matlab-dockerfile/blob/main/alternates/non-interactive/MATLAB-BATCH.md)
and [MATLAB batch licensing](https://github.com/matlab-actions#use-matlab-batch-licensing-token).

## Testing on GitHub

After publishing both `v3.1` tags, open **Actions → Test MATLAB action → Run workflow**
and choose a runner such as `windows-latest`. This manual test uses MATLAB R2025b to check direct execution,
timed execution, the working directory, launcher reuse and timeout outputs.

## License

See [LICENCE.txt](LICENCE.txt).

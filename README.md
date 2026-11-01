# Resource-Aware Federated Split Learning (RAFSL)

This repository provides the Python source files supplied for the research implementation of resource-aware split learning on edge platforms, together with related vanilla, U-shaped, and cluster-driven split-learning variants used in the experiments.

## Repository contents

The `source-code.zip` archive contains the supplied Python implementation files, organized into the original experiment folders:

- `Resource aware/` — resource-aware vanilla and U-shaped split-learning experiments (one-client/one-server and two-client/one-server variants).
- `Vanilla split learning/` — vanilla split-learning client/server examples.
- `u-shaped split learning/` — U-shaped split-learning examples, including MNIST and Pima dataset variants.
- `cluster-driven split learning/` — cluster-driven vanilla and U-shaped variants.

The source files are provided as the research code artifact. The archive intentionally excludes project reports, presentation files, manuscript PDFs, result images, macOS metadata, and nested backup archives.

## Software dependencies

The supplied scripts import the following third-party packages in different experiment variants:

- Python 3
- TensorFlow (including `tensorflow.keras`)
- NumPy
- Flask
- Requests
- psutil
- scikit-learn (used by selected variants)

Install the common dependencies with:

```bash
python -m pip install -r requirements.txt
```

Some resource-profiling scripts also invoke `iperf` as an external command. Install a compatible iperf executable separately and ensure it is available on the system PATH before running those experiments.

## Running the experiments

1. Download and extract `source-code.zip`.
2. Open the folder for the experiment variant you intend to run.
3. Review the client/server IP addresses, ports, dataset paths, and endpoint URLs in the scripts and adjust them for your test environment.
4. Start the server-side process first, then start the corresponding client process or processes in separate terminals/machines, as appropriate for that variant.
5. Ensure the participating machines can communicate over the configured network and that the required ports are permitted by the firewall.

The scripts represent separate experimental variants; they are not a single unified command-line application. Run only the client/server files belonging to the same experiment folder.

## Reproducibility and limitations

This is the supplied experimental source snapshot. The scripts have not been refactored into a packaged application, and execution may require environment-specific configuration. Resource measurements and network behavior depend on the host hardware, operating system, network conditions, and installed software. Verify the configuration and inspect each experiment's code before execution.

The repository does not include datasets or trained model checkpoints unless explicitly generated or downloaded by the scripts. Results may vary across environments.

## Citation

If you use this code in academic work, please cite the associated RAFSL research publication and acknowledge this repository. Add the final publication details here once they are available.

## License

No open-source license has been specified in this repository yet. Until a license is added, public availability does not by itself grant permission to reuse, modify, or redistribute the code.

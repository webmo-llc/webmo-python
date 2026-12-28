# webmo-python

A Python interface to [WebMO](https://www.webmo.net), the web-based interface to computational
chemistry programs (Gaussian, ORCA, GAMESS, NWChem, Psi4, and others). Use it to submit and monitor
jobs, retrieve energies, geometries and other properties, and display orbitals and spectra, from a
script or a Jupyter notebook. It needs an account on a WebMO server with the REST interface enabled.

- [Installation](#installation)
- [Quick start](#quick-start)
- [Core functionality](#core-functionality)
- [Jupyter notebooks](#jupyter-notebooks)
- [Rendering images outside Jupyter](#rendering-images-outside-jupyter)
- [Estimating run time](#estimating-run-time)
- [Molecular dynamics](#molecular-dynamics)
- [Sessions and credentials](#sessions-and-credentials)
- [WebMO version requirements](#webmo-version-requirements)

## Installation

```bash
pip install 'webmo[util]'
```

`pip install webmo` installs only the REST interface. The extras add:

| Extra | Adds |
|---|---|
| `util` | `webmo.util`: PubChem lookup, and energies, geometries, bond lengths and angles from results |
| `spectrum` | `webmo.spectrum`: line-broadened spectra |
| `gui` | `webmo.gui`: menus for choosing job options, in Jupyter or a terminal |
| `render` | [Images outside Jupyter](#rendering-images-outside-jupyter) |
| `all` | `util`, `spectrum` and `gui`, but not `render`, which has very large dependencies (a full Chromium browser); install it separately |

## Quick start

This optimizes a water molecule and calculates its vibrational frequencies with ORCA, then prints its energy and geometry:

```python
from webmo import WebMOREST, util

# prompts for the password; the session is closed at the end of the block
with WebMOREST("https://server/cgi-bin/webmo/rest.cgi", "alice") as rest:
    template = rest.get_templates("orca")["Optimize + Vib Freq"]
    variables = {"geometry": util.xyz_from_name("water"), "cartesianCoordinates": True,
                 "method": "B3LYP", "basisSet": "def2-TZVP"}
    input_file = rest.generate_input(template, variables)

    job = rest.submit_job("water", input_file, "orca")
    status = rest.wait_for_job(job)

    if status[job] == "complete":
        results = rest.get_job_results(job)
        print(util.get_energy(results, include_units=True))
        print(util.get_geometry(results))
        print(util.get_bond_length(results, 1, 2))   # atoms are numbered from 1
```

The later examples assume a logged-in `rest` object like this one.

## Core functionality

| Task | Methods |
|---|---|
| Find jobs | `get_jobs()`, `get_job_info()`, `get_folders()` |
| Run jobs | `get_engines()`, `get_templates()`, `generate_input()`, `submit_job()`, `wait_for_job()` |
| Get results | `get_job_results()`, `get_job_geometry()`, `get_job_output()`, `search_job_output()`, `get_job_output_lines()` |
| Manage jobs | `import_job()`, `delete_job()`, `get_job_archive()`, `get_job_spreadsheet()` |
| Users and server | `get_users()`, `get_user_info()`, `get_groups()`, `get_group_info()`, `get_status_info()` |

Every method has a full docstring, e.g. `help(WebMOREST.submit_job)`. Administrators can pass
`target_user` to `get_jobs()`, `get_folders()` and `get_engines()`.

### Preparing and submitting jobs

`get_templates(engine)` returns the engine's job templates by name, and `generate_input()` fills one
in. Variables left out take WebMO's defaults; `template["variables"]` lists them, with the options of
each dropdown. Engines may name an option differently from WebMO's menus;
`util.get_option_matching()` finds the value from the name in the menu:

```python
template = rest.get_templates("gamess")["Geometry Optimization"]
basis = util.get_option_matching(template, "basisSet", "6-31G(d)")   # "N31 NGAUSS=6 NDFUNC=1"
```

Some engines' templates (e.g. ORCA and GAMESS) expect a Z-matrix unless the `cartesianCoordinates`
variable is `True`, so set it when `template["variables"]` has it and the geometry is XYZ. GAMESS also
needs atomic numbers (`util.xyz_from_name(name, include_atomic_number=True)`), and xtb its own format
(`xtb_format=True`).

`submit_job()` also accepts input text that you wrote yourself. Choose the cores with `nodes` and
`ppn`. Only servers that run jobs through an external batch queue also need `queue`;
`get_engines()` lists the engines and any queues available to you.

### Finding jobs and getting results

```python
jobs = rest.get_jobs(engine="orca", status="complete")

results = rest.get_job_results(123)
util.get_energies(results)                  # every energy, by type
util.get_dipole_moment(results)
util.get_bond_angle(results, 2, 1, 3)
results["properties"].keys()                # everything WebMO parsed from the output

rest.search_job_output(123, "FINAL SINGLE POINT ENERGY", context=0)   # only the matching lines
```

### Exporting and importing

```python
with open("jobs.tgz", "wb") as f:           # an archive that WebMO can import
    f.write(rest.get_job_archive(123, 124))
with open("jobs.csv", "w") as f:            # a summary spreadsheet
    f.write(rest.get_job_spreadsheet(123, 124))

job = rest.import_job("old calculation", "/path/to/output.log", "gaussian")
```

## Jupyter notebooks

`display_job_property()` shows WebMO's own view of a molecule, orbital, surface or spectrum:

```python
image = await rest.display_job_property(123, "mo", property_index=5)
image.save("orbital.png")
image
```

Other properties include `"geometry"`, `"vibrational_mode"`, `"esp"`, `"ir_spectrum"` and
`"hnmr_spectrum"`; see `help(WebMOREST.display_job_property)`.

`webmo.gui.JupyterGUI` shows menus for the template variables you choose. After making the
selections, call `get_variables()` in a later cell:

```python
from webmo.gui import JupyterGUI

template = rest.get_templates("orca")["Optimize + Vib Freq"]
gui = JupyterGUI(template, ["method", "basisSet"],
                 {"geometry": util.xyz_from_name("water"), "cartesianCoordinates": True})
gui.display()
```

```python
input_file = rest.generate_input(template, gui.get_variables())
```

`ConsoleGUI` does the same in a terminal.

## Rendering images outside Jupyter

`render_job_property()` produces the same images as `display_job_property()` from any Python script,
using WebMO's viewers in a headless browser. It needs an optional dependency:

```bash
pip install 'webmo[render]'
python -m playwright install chromium
```

```python
rest.render_job_property(123, "mo", "homo.png", property_index=12, width=600, height=600)
rest.render_job_property(123, "ir_spectrum", "ir.png")
png_bytes = rest.render_job_property(123, "esp")
```

The browser starts on the first call and is reused for later ones, so rendering many images is
fast; `rest.close_renderer()` shuts it down. `render_job_property()` is synchronous and cannot be
used inside a Jupyter notebook; use `await rest.display_job_property(...)` there.

On Linux, Chromium also needs some system libraries. On Debian/Ubuntu, run
`python -m playwright install-deps chromium`. On RHEL/Rocky/Fedora, install them with dnf,
e.g. `dnf install mesa-libgbm libdrm nss atk`.

## Estimating run time

`estimate_job()` gives the CPU-time estimate shown on WebMO's job submission page, and its
recommendations for density fitting and direct SCF. It takes the same template and variables as
`generate_input()`, and the same `queue`, `nodes` and `ppn` as `submit_job()`.

```python
template = rest.get_templates("orca")["Optimize + Vib Freq"]
variables = {"geometry": util.xyz_from_name("caffeine"), "cartesianCoordinates": True,
             "method": "B3LYP", "basisSet": "def2-TZVP", "nproc": 8}
result = rest.estimate_job(template, variables, nodes=1, ppn=8)
print(result["formatted"])   # e.g. "~20-40 minutes", or "unknown" (see result["unknown_reason"])
print(result["recommend"])   # e.g. {"densityFitting": "on", "directSCF": "on"}

variables.update(result["recommend"])
job = rest.submit_job("caffeine", rest.generate_input(template, variables), "orca", nodes=1, ppn=8)
```

WebMO estimates common job types, methods and basis sets, for elements up to krypton; otherwise
`result["seconds"]` is -1. For a coordinate scan, pass `scan_points` (and `scan_optimized=True` for
relaxed scans).

## Molecular dynamics

WebMO 27 (Enterprise or Cloud) runs classical molecular dynamics with GROMACS and Tinker. An MD
project is a chain of jobs, each from one of the engine's templates: **MD Equilibrate** builds and
equilibrates the system from a structure, **MD Production** continues it, and **MD Analyze
Trajectory** analyzes a production run. WebMO gives no run-time estimate for MD jobs.

A GROMACS Equilibrate job takes the structure as a PDB file (not mmCIF), here from the RCSB Protein
Data Bank. A force field has no parameters for ligands, so leave them out with `removeResidues` (and
chains with `removeChains`); `util.pdb_contents()` lists what the structure has.

```python
templates = rest.get_templates("gromacs")

pdb = util.pdb_from_id("1a3n")
print(util.pdb_contents(pdb)["hetero"])     # {'HEM': 4, 'HOH': 451}
equilibrate = rest.generate_input(templates["MD Equilibrate"], {"removeResidues": "HEM"})
job = rest.submit_job("hemoglobin", equilibrate, "gromacs", ppn=8, structure=pdb)
rest.wait_for_job(job)

production = rest.generate_input(templates["MD Production"], {"simTime": "1000"})   # ps
run = rest.submit_job("hemoglobin 1 ns", production, "gromacs", ppn=8, checkpoint_job=job)
```

A Production or Analyze job continues the job given as `checkpoint_job`, which must have a saved
system. The results include the system, the stages, the performance and every plotted series
(energies, RMSD, RMSF, RDF, ...):

```python
results = rest.get_job_results(run)
summary = util.get_md_summary(results)       # everything but the series' data
print(summary["simulated_time"], list(summary["series"]))
energies = util.get_md_series(results, "energies")
temperature = energies["columns"]["temperature"]   # energies["units"]["temperature"] == "K"
frame = util.get_md_series(results, "energies", as_dataframe=True)   # needs pandas
```

Series of more than 10,000 rows are thinned; the CSV files in the job's archive
(`get_job_archive()`) have every row.

## Sessions and credentials

`WebMOREST(base_url, username, password)` logs in and creates a REST session, by default for 24 hours.
Without a password, it prompts for one, and for a code if the account uses multi-factor
authentication (or pass `totp`). `close()`, or leaving a `with` block, ends the session.
`WebMOREST.from_token()` uses an existing session, and leaves it open.

To keep credentials out of scripts, put them in `~/.webmo/.env` (or `.env` in the working directory),
readable only by you and never committed to version control:

```
WEBMO_URL=https://server/cgi-bin/webmo/rest.cgi
WEBMO_USERNAME=alice
WEBMO_PASSWORD_CMD=pass show webmo
```

`WEBMO_PASSWORD_CMD` is a command that prints the password, e.g. from a password manager;
`WEBMO_PASSWORD` gives the password itself. Then:

```python
from webmo import config

rest = config.connect()
```

With multi-factor authentication, `config.login(totp="123456")` logs in and saves the session's token
in the file, for `connect()` to use until it expires.

### Longer sessions

On WebMO 27 Enterprise, a client may ask for a longer, labelled session, which the user can see and
revoke on the Connected Apps tab of Edit User; the server caps its length at the administrator's
"Maximum REST session length (days)":

```python
rest = WebMOREST(base_url, "alice", password, expiration=90 * 24, label="My script")
print(rest.expires)  # the session's expiration time (Unix time)
```

### How credentials are sent

The session credentials are sent in `X-WebMO-Username` / `X-WebMO-Token` request headers when the
server supports them (WebMO 27 and later), so they don't appear in URLs or web server logs; with older
servers they are sent as URL parameters. This is checked once, on the first request; pass
`auth_headers=False` to always use URL parameters.

## WebMO version requirements

| Feature | WebMO version |
|---|---|
| `display_job_property()`, `render_job_property()` | 24 or later |
| `util.get_energy()` | 25 or later |
| `estimate_job()`, `search_job_output()`, `get_job_output_lines()` | 26 or later |
| Credentials in request headers | 27 or later |
| Molecular dynamics | 27 or later, Enterprise or Cloud |
| Sessions longer than 24 hours | 27 or later, Enterprise |

`rest.get_status_info()["version"]` gives your server's version. On an older server, `estimate_job()`
and the output search raise `webmo.UnsupportedServerError`.

## License

MIT; see [LICENSE](https://github.com/webmo-llc/webmo-python/blob/main/LICENSE).

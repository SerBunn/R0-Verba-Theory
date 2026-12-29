# Softening of the radial mode in artificial skyrmions stabilized by radial stray fields

**R0 frequency versus antidot diameter &nbsp; · &nbsp; Verba extension v2** &nbsp; | &nbsp; Zero applied field

1. Open [Try JupyterLab](https://jupyter.org/try-jupyter/lab/) and drag this single notebook into the **left file panel**. Open it and select **Python 3.13 (XPython)** if asked.
2. When the kernel status reads **Idle**, choose **Run → Run All Cells**. The interactive calculator appears in the **last cell**. To inspect the equations and inputs, expand the collapsed code cells. All **six reference figures** are visible before execution.
3. Click **Verify 80 nm** for a fresh numerical check. For other calculations choose the sweep, materials and model, then click **Calculate**.

The **Neel-to-unconventional skyrmion transition** is identified by the softening of the radial mode (R0). The reference run uses 53 theory samples and 14 MuMax3 frequencies. The expected transition is **85.305 nm** and the RMS frequency difference is **0.258 GHz**. **AD** stands for **antidot**. Figures 1–3 use its radius $R$. The extension and simulation table use its diameter $d_{\mathrm{ad}}=2R$ in nm.

**Notation** &nbsp; IP = in-plane &nbsp; · &nbsp; OOP = out-of-plane &nbsp; · &nbsp; SL = soft layer &nbsp; · &nbsp; HL = hard layer.

## Contents

Send **R0_Verba_v2_JupyterLite.ipynb** by itself for an interactive review. When using the ZIP, extract it first. Only the notebook goes into the JupyterLab file panel. No Python installation, separate scripts or external data files are needed. Allow time for the browser to load XPython and its packages.

* **figures/** contains Figures 1–6 in PNG and SVG.
* **tables/** contains the sweep, radial profiles, comparison with MuMax3 and the original toy model curves. Use **R0-MuMax3.csv** as the input template.
* **settings.json** describes the reference run. Frequencies are in GHz and SI units are scaled as indicated in the notebook.
* **Review.md** contains all six reference figures, captions and the method.

## What to verify

1. **Verify 80 nm** performs a fresh solve with the v2 parameters. A pass requires agreement with the table for ten quantities, including both frequencies. The tolerance for each quantity is 2 × 10⁻⁸ plus 3 × 10⁻⁶ times its absolute reference value.
2. In **AD sweep**, select **One diameter or a list** and enter **90.05** to solve a diameter outside the embedded table. Click **Calculate**. A single diameter gives a frequency. Locating the transition requires a sweep on both sides.
3. For a complete independent sweep, use the reference diameter grid and select **Model & mesh → Recompute all points**. This may take several minutes. Use **Reset to v2** to return to the embedded data.
4. **Figures 1–3** defaults to traces from the original illustrations. Choose **Current toy model** to evaluate the equations for your selected materials. Figures 4–6 follow the numerical extension.
5. The six figures at the start of the notebook always show the reference examples. The last cell contains all interactive results. Use **Export run** there to download updated data and figures.

## Using the calculator

**First check.** The soft layer (SL) is continuous beneath the antidot in the hard layer (HL). At 80 nm the reference solve should give 2.131502 GHz for coupled motion and 4.184657 GHz with the HL fixed at its relaxed orientation. The verification button checks these frequencies and eight additional quantities against the embedded v2 table. It always uses the reference stack and preserves the menu settings.

**Change the structure.** Choose **AD sweep → One diameter or a list** and enter `80` for one point or `84, 85, 85.3, 85.32, 86` to resolve the transition. A long fresh sweep may take several minutes in a browser. **Recompute all points** bypasses both the embedded values and the session cache.

**Compare data.** Under **Simulation**, load a UTF-8 table with the headers `AD_nm,R0_frequency_GHz` and one frequency per diameter. The default 14 points can be restored or switched off. Theory is independent of the simulation. The program interpolates squared frequencies within the sweep, with a separate coupled branch on each side of the zero. No extrapolation is used.

**Save the calculation.** Click **Export run**, then the download link. The ZIP contains settings, numerical tables and six figures in PNG and SVG. For a colleague, send this original notebook. A browser workspace URL does not contain your uploaded files.



The embedded figures show the reference examples. Choose **Figures 1–3 → Current toy model** to recalculate the first three with your selected stack. Figures 4–6 show the numerical extension. The fourfold factor for the radial IP stray field belongs only to the toy model.

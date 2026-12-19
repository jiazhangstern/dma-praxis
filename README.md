# Praxis Decision Studio and DMA Praxis

Two Excel add-ins for teaching and learning decision models, for Excel on Mac and Windows. Both are free for
coursework, self-study, teaching and evaluation, for the period stated in the license agreement (`LICENSE.txt` in
each download). After that period, a license code keeps either one working, and the same code works in both.

- **Praxis Decision Studio 1.0.0** adds two tabs to Excel. **DMA Praxis**: simulation, optimization and decision
  trees. **DS Praxis**: data preparation, statistics, charts and machine learning. Its analysis engine is built on
  Python and its scientific libraries, so it is a larger download. For optimization it can also use Gurobi or COPT,
  if you have a license for them and have installed them.
- **DMA Praxis 0.7.1** adds the DMA Praxis tab only: simulation, optimization and decision trees. It does not use
  Python, so it is a small download. It also runs on Intel Macs and on Windows PCs with Smart App Control on.

## Which one to download

| | Praxis Decision Studio 1.0.0 | DMA Praxis 0.7.1 |
|---|---|---|
| Simulation, optimization, decision trees | Yes | Yes |
| Data preparation, statistics, charts, machine learning | Yes | No |
| Gurobi or COPT (your own license and installation) | Yes | No |
| Download size | Mac 162 MB, Windows 232 MB | Mac 12 MB, Windows 10 MB |
| Mac | Apple silicon, macOS 14 or later | Apple silicon or Intel, macOS 13.3 or later |
| Windows | Windows 10 or 11 (x64), Smart App Control off | Windows 10 or 11 (x64) |
| After the free period | Keeps working with a license code | Keeps working with a license code |

Both need desktop Excel for Microsoft 365 or Office 2021/2024.

If you need only simulation, optimization and decision trees, DMA Praxis 0.7.1 is enough. Choose Praxis Decision
Studio if you also need the data tools, or want to use Gurobi or COPT. Install only one of the two: Praxis Decision
Studio contains everything in DMA Praxis 0.7.1, and installing it removes DMA Praxis from your computer.

## Download

**Praxis Decision Studio 1.0.0**

- **Mac:** [Praxis-Decision-Studio-1.0.0-for-Mac.zip](https://github.com/jiazhangstern/dma-praxis/releases/download/release-2026-12-18/Praxis-Decision-Studio-1.0.0-for-Mac.zip). Unzip it and open the installer inside.
- **Windows:** [Praxis-Decision-Studio-1.0.0-for-Windows.zip](https://github.com/jiazhangstern/dma-praxis/releases/download/release-2026-12-18/Praxis-Decision-Studio-1.0.0-for-Windows.zip). Choose Extract All, then open
  `Install Praxis.cmd` in the extracted folder.

**DMA Praxis 0.7.1** (update of December 18, 2026)

- **Mac:** [DMA-Praxis-0.7.1-for-Mac-r22.zip](https://github.com/jiazhangstern/dma-praxis/releases/download/release-2026-12-18/DMA-Praxis-0.7.1-for-Mac-r22.zip). Unzip it and open the installer inside.
- **Windows:** [DMA-Praxis-0.7.1-for-Windows-r22.zip](https://github.com/jiazhangstern/dma-praxis/releases/download/release-2026-12-18/DMA-Praxis-0.7.1-for-Windows-r22.zip). Choose Extract All, then open
  `Install DMA Praxis.cmd` in the extracted folder.

On Windows, extract the zip into your Downloads folder: Extract All fails when the folder's path is long. When you
open the `.cmd` file, Windows may warn that its publisher is unknown, because a `.cmd` file cannot carry a signature;
choose **Run**. Praxis.exe and the Excel add-in inside are signed by Jiawei Zhang.

Each zip contains the license and installation instructions. All downloads are on the
**[Releases page](https://github.com/jiazhangstern/dma-praxis/releases/latest)**.

### Windows PCs with Smart App Control

Smart App Control is a security setting of Windows 11. When it is on, Windows blocks program files that are not
signed and that it does not know yet. The analysis engine of Praxis Decision Studio is built on Python and its
scientific libraries (NumPy, pandas, scikit-learn and others), which come as hundreds of such files, so on a PC with
Smart App Control on, Windows would block Praxis Decision Studio. Its installer checks this first: if Smart App
Control is on, or in evaluation (Windows may turn it on later), the installer stops without changing anything. On
such a PC, use **DMA Praxis 0.7.1**; it does not depend on those files. You can see the setting in
**Windows Security > App & browser control > Smart App Control settings**. Leave the setting as it is.

## Guide and example

On the same Releases page:

- [DMA-Praxis-Step-by-Step-Guide.pdf](https://github.com/jiazhangstern/dma-praxis/releases/download/v0.6.5/DMA-Praxis-Step-by-Step-Guide.pdf): slides that build a simulation and a stochastic optimization model step by step,
  using a portfolio of 20 corporate bonds.
- [Bond_Portfolio_Completed_Models.xlsx](https://github.com/jiazhangstern/dma-praxis/releases/download/v0.6.5/Bond_Portfolio_Completed_Models.xlsx): the finished models of that example.

## Sharing

You may share the link to this page with anyone. Please do not share the installers or zip files themselves: send
the link instead, so that everyone gets the current version and its license.

## License

Free for coursework, self-study, teaching and evaluation. The full terms are in `LICENSE.txt` inside each download;
installing Praxis Decision Studio or DMA Praxis means accepting them.

## Contact

Jiawei Zhang, jz31@stern.nyu.edu, for questions and permission requests.

Microsoft and Excel are trademarks of Microsoft Corporation. Praxis Decision Studio and DMA Praxis are independently
developed and distributed by Jiawei Zhang and are not affiliated with or endorsed by Microsoft.

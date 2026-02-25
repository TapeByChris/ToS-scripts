# ToS Scripts

A small collection of Thinkorswim (ThinkScript) studies for charting common levels and signals. Each file is a standalone script you can paste into a new ThinkScript study.

## Files
- `30-50EM_CLoud.txt`: Configurable EMA cloud with optional EMA lines. Useful for visualizing a fast/slow EMA trend band.
- `CL_9213450_EMA`: EMA cloud stack (9/21, 13/15, 34/50) plus long-term 180/200 trend cloud and bias coloring.
- `CL_OrderPercentage`: Plots percentage target levels from average price (or a manual price) with labels.
- `CL_PDPMLevels.txt`: Currently empty placeholder.
- `CL_PMlevels.txt`: Premarket high/low/mid tracker with misprint filtering; locks at 9:30 and plots levels through a configurable end time with labels/bubbles.
- `CL_RSI.txt`: Multi-timeframe RSI (base + selectable aggregation) with thresholds and optional cloud.
- `Orb.txt`: Opening Range Breakout (ORB) levels with dots, arrows, lines, cloud, and status labels.

## Usage
1. Open Thinkorswim.
2. Create a new Study.
3. Paste the script from one of the files above.
4. Save and add it to your chart.

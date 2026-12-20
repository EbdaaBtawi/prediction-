# 📈 Prediction Challenge | تحدّي التوقّع

**An interactive Arabic game that lets visitors think like a business analyst: read the trend, predict what comes next, then make a decision.**

### 🔗 [Play it live](https://ebdaabtawi.github.io/prediction-/)

<img src="images/preview.jpg" alt="Prediction Challenge start screen" width="360"/>

Built for the **Business Intelligence & Analytics (BIA-1) booth** at the Data Management and Governance Projects Exhibition (Department of Data Science, Umm Al-Qura University, November 2026). The booth was based on the BI & Analytics domain of SDAIA's National Data Index (NDI).

> Team project. The game was built by a teammate on our BIA-1 team, and I host it here. My own contribution was the [interactive event invitation](https://github.com/EbdaaBtawi/bia-invitation).

## How it works
1. **Read the scenario.** Each round opens with a short business situation and a line chart that stops partway through.
2. **Predict.** Drag the end of the line to where you think the trend will go, before the timer runs out.
3. **See the reality and decide.** The real line is revealed, and you score up to 70 points for how close your prediction was. Then you choose a business decision based on the numbers, which is worth extra points.

There are three rounds from different domains:

| Round | Domain | What you predict |
|---|---|---|
| 1 | 🎓 Education | Students connected to the university app |
| 2 | 🛒 Retail | Sales at an ice-cream shop |
| 3 | ✈️ Travel & tourism | Round-trip ticket prices |

Each round ends with a short **BI takeaway** linking the round to real analyst work. Scores are saved on a **leaderboard**, kept in the browser's local storage.

## Built with
- A single `index.html` file in plain HTML, CSS and JavaScript, with no libraries or build step
- Pointer events for drag-to-predict on both touch and mouse
- An Arabic, right-to-left interface designed for phones and tablets at the booth
- Hosted on GitHub Pages

## Run locally
Open `index.html` in any modern browser.

> The data in the game is made up for illustration only.

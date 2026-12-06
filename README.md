# ChessAnalyzer for macOS & Windows

Free offline **Stockfish 19** chess game analyzer for **macOS (Apple Silicon & Intel)** and **Windows 10 & 11 (x64)**, built by the maker of [ChessAnalyzer](https://chessanalyzer.pro/).

- **Website & Web App:** https://chessanalyzer.pro/
- **Desktop Download Page:** https://chessanalyzer.pro/windows
- **Chess.com Game Review:** https://chessanalyzer.pro/chess-com-game-review
- **Lichess Game Analysis:** https://chessanalyzer.pro/lichess-game-analysis
- **Online PGN & FEN Analyzer:** https://chessanalyzer.pro/pgn-analyzer
- **Tactics Puzzles:** https://chessanalyzer.pro/puzzles
- **Interactive Openings:** https://chessanalyzer.pro/openings

## Features

- **100% offline Stockfish 19 (Full NNUE):** Open, paste, or drag-and-drop `.pgn` files and run fast native game reviews with no internet connection required.
- **Complete game review:** Move grades (Brilliant, Great, Best, Mistake, Blunder), accuracy scores, evaluation graph, and best continuations.
- **Offline training included:** 3,090+ tactics puzzles, timed Puzzle Sprint, guided interactive openings, and your saved Blunder Bank.
- **Online Chess.com, Lichess & Coach Rook:** Connect online anytime to fetch public Chess.com and Lichess games by username and get Coach Rook's written and spoken move explanations.
- **Warm Walnut Studio UI:** Dark Espresso & Warm Parchment light themes, collapsible sidebar, quick-jump command palette (`⌘K` / `Ctrl+K`), and keyboard navigation.
- **Free & independent:** No ads, no accounts, no paywalls, and no daily review limit.

## Download

Grab the latest release from [Releases](https://github.com/mhdws/chessanalyzer-desktop/releases):

- **macOS (Apple Silicon M1–M4 & Intel, macOS 12+):** `ChessAnalyzer-0.4.0-macos-universal.dmg`
- **Windows 10 & 11 (64-bit x64):** `ChessAnalyzer-0.4.0-windows-x64.msi` (installer) or `ChessAnalyzer-0.4.0-windows-x64-portable.zip` (portable)

### First-launch notes

- **macOS:** Because this indie build is not notarized with a paid Apple Developer certificate yet, macOS Gatekeeper may warn on first launch. After dragging `ChessAnalyzer.app` to Applications, run once in Terminal:
  ```bash
  xattr -cr /Applications/ChessAnalyzer.app
  ```
- **Windows:** If Windows SmartScreen prompts on an unsigned build, click **More info → Run anyway**.

## Support

ChessAnalyzer is free with no ads or subscriptions. If it helps your chess, you can support hosting and Coach Rook's voice on [Ko-fi](https://ko-fi.com/chessanalyzer) or via [chessanalyzer.pro](https://chessanalyzer.pro/about).

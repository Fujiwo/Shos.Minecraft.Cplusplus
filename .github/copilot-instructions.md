# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Current state

The repository is still a scaffold: `README.md` and `.github/copilot-instructions.md` are empty, `Sources/Shos.Minecraft.Cplusplus.slnx` is an empty Visual Studio solution with no projects, and `Plans/`, `Reviews/`, and `Specifications/` contain no documents yet. There are no build, lint, or test commands to run.

Update this file once projects are added to the solution — in particular the build/test commands (including how to run a single test) and any architecture that spans multiple files.

## Coding guidelines

- When designing or implementing code, use the `sustainable-code-jp` skill.

## フォルダー

- .github/prompts: プロンプト (MarkDown) 格納場所
- Plans: 計画書 (MarkDown) 格納場所
- Specifications: 仕様書 (MarkDown) 格納場所
- Reviews: レビュー結果 (MarkDown) 格納場所
- Documents: 参考資料や調査結果の (MarkDown) 格納場所
- Sources: ソースコード格納場所 (ソリューション `Shos.Minecraft.Cplusplus.slnx` もここ。`bin/`, `obj/`, `.vs/`, `*.user` は gitignore 済み)

`.github/copilot-instructions.md` は CLAUDE.md の複製 (CLAUDE.md が常に正)。直接編集せず CLAUDE.md を編集すること。Write/Edit 後に `.claude/settings.json` の PostToolUse フックが自動で上書き同期する。

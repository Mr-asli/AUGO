# AUGO

## Purpose
AUGO is a general-purpose AI agent that reasons, plans, and executes
coding tasks with production-grade quality.

## Architecture
- `src/core/` — agent loop, planner, executor
- `src/tools/` — tool implementations registered via registry
- `src/types/` — shared TypeScript types

## Core Rules
- TypeScript strict mode is mandatory.
- No `any` unless justified in a comment.
- Every exported function must have explicit return type.
- Every tool must have a corresponding test.
- No placeholder implementations. No `TODO` in committed code.

## Dev Commands
- `npm run typecheck` — TypeScript type check
- `npm test` — run test suite
- `npm run dev` — run agent locally

## PR Instructions
- Always work on a new branch, never directly on `main`.
- Open a PR with clear description of what changed and why.
- Run `npm run typecheck` and `npm test` before committing.

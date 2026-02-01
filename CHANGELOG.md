# Changelog

All notable changes to OpenClaw Board will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Added
- Initial release of OpenClaw Board
- Kanban-style task management for human-AI collaboration
- Multiple board views: Board, Table, Timeline
- Real-time WebSocket updates across all connected clients
- Drag-and-drop task reordering and status changes
- Task priorities (LOW, MEDIUM, HIGH, CRITICAL)
- Task origins (HUMAN, AI) with visual indicators
- Rich markdown descriptions with preview
- Comments system with markdown support
- Subtasks with completion tracking
- Task attachments support
- Activity timeline showing all task changes
- Tag management with color coding
- Task dependencies (blocked by / blocking)
- Story points estimation
- Task archiving with auto-archive on completion
- Search and filter capabilities
- Docker Compose deployment
- PostgreSQL database with Prisma ORM
- Dark mode support

### Technical
- Next.js 16 with React 19
- TypeScript throughout
- Tailwind CSS v4 for styling
- Radix UI components
- Server-side rendering and API routes
- WebSocket server for real-time updates
- Prisma with PostgreSQL adapter
- Docker multi-stage build

---

## Release Notes

### v0.1.0 (Upcoming)
First public release of OpenClaw Board - a collaborative Kanban board designed for human-AI teamwork. Track tasks, spawn sub-agents, and manage complex projects with real-time updates and rich task management features.

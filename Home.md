# Mafia Game Wiki

Welcome to the Mafia Game wiki! This multiplayer web game recreates the classic party game Mafia (also known as Werewolf) in a digital format.

## Quick Navigation
- [Game Rules](#game-rules)
- [Role Guide](#role-guide)
- [Setup Guide](#setup-guide)
- [Technical Architecture](#technical-architecture)
- [Contributing Guide](#contributing-guide)

# Game Rules

## Basic Concept
Mafia is a social deduction game where players are secretly divided into two teams: Town and Mafia. The Mafia knows who their teammates are, while the Town must figure out who the Mafia members are.

## Player Roles
1. **Mafia (Evil)**
   - Know other mafia members
   - Goal: Eliminate the town majority

2. **Town (Good)**
   - Don't know other roles
   - Goal: Eliminate all mafia members

### Special Roles
- **Detective**: Can investigate one player each night
- **Doctor**: Can protect one player each night
- **Villager**: Regular townsperson with no special abilities

## Player Distribution
| Players | Mafia | Detective | Doctor | Villager |
|---------|--------|-----------|---------|-----------|
| 6-8     | 2      | 1         | 1       | 2-4       |
| 9-11    | 3      | 2         | 1       | 3-5       |
| 12-14   | 4      | 2         | 2       | 4-6       |
| 15      | 4      | 2         | 2       | 7         |

# Role Guide

## Mafia 🔪
- **Goal**: Eliminate town majority
- **Ability**: Vote during elimination
- **Strategy**: Blend in with townspeople

## Detective 🔍
- **Goal**: Find the mafia
- **Ability**: Investigate one player per night
- **Strategy**: Share information carefully

## Doctor 💉
- **Goal**: Protect the town
- **Ability**: Save one player per night
- **Strategy**: Keep important roles alive

## Villager 🏘️
- **Goal**: Help town find mafia
- **Ability**: Vote during elimination
- **Strategy**: Observe and deduce

# Setup Guide

## Prerequisites
- Node.js (v18+)
- npm/yarn
- Pusher account

## Local Development Setup

1. **Clone Repository**
   ```bash
   git clone [repository-url]
   cd mafia-game
   ```

2. **Install Dependencies**
   ```bash
   npm install
   ```

3. **Environment Configuration**
   Create `.env.local` file:
   ```env
   PUSHER_APP_ID=your_app_id
   PUSHER_KEY=your_key
   PUSHER_SECRET=your_secret
   PUSHER_CLUSTER=your_cluster
   ```

4. **Start Development Server**
   ```bash
   npm run dev
   ```

5. **Access Application**
   Open [http://localhost:3000](http://localhost:3000)

# Technical Architecture

## Tech Stack
- **Frontend**: Next.js 14, React, TypeScript
- **Styling**: Tailwind CSS, Shadcn UI
- **Real-time**: Pusher WebSockets
- **Deployment**: Vercel

## Key Components

### Room Management
- Unique room codes
- Player tracking
- Game state management

### Role Assignment
- Dynamic distribution based on player count
- Random role shuffling
- Special role allocation

### Real-time Communication
- WebSocket channels per room
- Event-based updates
- State synchronization

## Data Flow
1. Room Creation → Host Assignment
2. Player Joins → Room Update
3. Game Start → Role Assignment
4. Game Events → Real-time Updates

# Contributing Guide

## Getting Started
1. Fork the repository
2. Create feature branch
3. Make changes
4. Submit pull request

## Development Guidelines
- Follow TypeScript best practices
- Use meaningful commit messages
- Add comments for complex logic
- Update documentation

## Code Style
- Use ESLint configuration
- Follow Prettier formatting
- Maintain type safety

## Testing
- Test with multiple players
- Verify role distribution
- Check real-time updates
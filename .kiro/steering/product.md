# Product Overview

Spirit of Kiro is an infinite crafting workshop game that demonstrates AI-powered game mechanics. The game was developed as a demo project for Kiro, with >95% of the code written by prompting Kiro.

## Core Gameplay

- **Infinite Item Generation**: Every item is unique with AI-generated descriptions, damage values, and quirks
- **Free-form Crafting**: Use item skills/quirks on other items with AI-calculated outcomes (cut, smash, glue, weld, paint, cook, enchant, etc.)
- **Item Appraisal**: Sell crafted items to an AI appraiser that determines their value
- **Shared Item Pool**: Discarded items go into a shared pool for other players to pull from, improving performance at scale

## Architecture

Three-component system:
1. **Game Client**: Vue.js-based game engine with tile grid system and interactive game objects
2. **Game Server**: WebSocket server with DynamoDB storage and AWS Bedrock AI integration
3. **Item Images Service**: AI-powered image generation with vector matching to reuse similar images

## Design Philosophy

- AI enables emergent interactions impossible in traditional gaming (no hardcoded crafting recipes)
- Performance improves with scale (shared item pool, vector-matched images)
- Items have flexible, non-schema metadata that AI interprets semantically

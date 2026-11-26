# AI Memory: How AI Remembers Users Across Chats

Date: 2026-11-26

## What is it?

- AI tools like Claude and GPT can "know" you in a new chat
- They do this by saving useful facts about you in a database
- The model itself does not remember anything

## Why does it matter?

- Every new chat starts empty for the model
- Without memory, you would repeat your name, skills and preferences every time
- Memory makes replies personal from the first message

## How it works

### Chat 1: Save memory

- You talk to the AI
- The AI spots useful facts (name, skills, preferences)
- It calls a tool: `upsert_user_context`
- The backend saves the facts in the User Context DB

### Chat 2: Load memory

- You start a new chat
- The backend fetches your saved context from the DB
- The context is added to the AI's prompt
- The AI replies like it already knows you

## Diagram

- See `diagram.excalidraw`

## Key points

- Memory lives in the database, not inside the model
- The model is stateless: each chat starts fresh
- Saving happens through a tool call (`upsert_user_context`)
- Loading happens in the backend, before the AI sees your message
- Upsert means: update if it exists, insert if it is new
- The saved context is just text added to the prompt

## Problem it solves

- When the user opens a new chat, the AI should already know the user

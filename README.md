# ChatGPT Clone

A real-time chat application that mimics the ChatGPT interface, built with React, Redux, Node.js, Express, and Socket.io, integrated with OpenAI's API.

## Tech Stack

**Client:**

- React 19
- Redux Toolkit
- Vite
- Socket.io Client

**Server:**

- Node.js
- Express
- Socket.io
- OpenAI SDK

## Project Structure

```
chatgpt-clone/
├── client/          # React frontend
│   ├── src/
│   │   ├── components/
│   │   │   ├── chat/       # Chat components (Messages, Message, NewMessageInput, Chat)
│   │   │   ├── dashboard/  # Dashboard and state management
│   │   │   └── sidebar/    # Sidebar components
│   │   ├── socket/         # Socket connection
│   │   ├── store.ts        # Redux store
│   │   └── main.tsx        # Entry point
│   └── package.json
├── server/          # Node.js backend
│   ├── src/
│   │   ├── index.ts        # Express server setup
│   │   ├── socketServer.ts # Socket.io handlers
│   │   └── openai.config.ts # OpenAI configuration
│   └── package.json
└── README.md
```

## Getting Started

1. **Install dependencies:**

   ```bash
   cd client && npm install
   cd ../server && npm install
   ```

2. **Configure environment variables:**

   Create a `.env` file in the `server` directory:

   ```
   OPENAI_API_KEY=your_openai_api_key
   PORT=3000
   ```

3. **Run the server:**

   ```bash
   cd server
   npm run dev
   ```

4. **Run the client:**

   ```bash
   cd client
   npm run dev
   ```

5. Open http://localhost:5173 in your browser.

## Features

- Real-time chat with streaming responses
- Chat history persistence
- Multiple conversation support
- Create and delete conversations
- Responsive design


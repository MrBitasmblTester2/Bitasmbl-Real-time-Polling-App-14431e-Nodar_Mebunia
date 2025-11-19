# Bitasmbl-Real-time-Polling-App-14431e-Nodar_Mebunia

## Description
Build a web application where users can create polls, vote in real-time, and view live results with dynamic charts. The project emphasizes interactive UI, real-time data updates, and social engagement.

## Tech Stack
- Nuxt.js
- SignalR

## Requirements
- Allow users to create, edit, and delete polls
- Support user interactions such as liking or commenting on polls
- Display poll results in dynamic charts
- Enable real-time voting updates for all users

## Installation
Follow these steps to set up the project locally:

1. Clone the repository using the repo owner username:

   git clone https://github.com/MrBitasmblTester2/Bitasmbl-Real-time-Polling-App-14431e-Nodar_Mebunia.git

2. Change into the project directory:

   cd Bitasmbl-Real-time-Polling-App-14431e-Nodar_Mebunia

3. Install project dependencies (Nuxt.js frontend and general JS dependencies):

   npm install

4. Install the SignalR client library (for real-time connectivity from the frontend):

   npm install @microsoft/signalr

5. If the repository includes additional server code for a SignalR hub or REST API, follow any server-specific install instructions located in the server directory. (No server technology is assumed here; install steps for the server belong to that server's README if present.)

## Usage
- Start the Nuxt.js development server:

  npm run dev

  This serves the frontend, typically at http://localhost:3000.

- For production builds:

  npm run build
  npm run start

- Real-time functionality requires a SignalR-enabled server (SignalR hub) that the frontend connects to. If the repository contains a server implementation, start that server according to its instructions so the frontend can:
  - Call REST endpoints to create/edit/delete polls, submit votes, and post likes/comments
  - Connect to the SignalR hub to receive live updates for votes, likes, and comments

- Open the frontend in a browser and create or join polls. Voting actions should update all connected clients in real time and update dynamic charts that visualize poll results.

## Implementation Steps
1. Initialize the Nuxt.js project structure (pages, components, store) or verify the existing Nuxt project in the repository.
2. Add a Polls page and components for:
   - Poll creation and edit form
   - Poll list and single poll view
   - Like and comment UI components
   - Voting interface and chart display component
3. Install and configure the SignalR JavaScript client (@microsoft/signalr) in the frontend to open a connection to the SignalR hub on the server.
4. Implement frontend services that call REST API endpoints for CRUD operations on polls, posting comments, and registering likes.
5. Implement a client-side real-time handler that:
   - Subscribes to SignalR events (e.g., voteUpdated, pollCreated, pollDeleted, commentAdded, likeUpdated)
   - Updates local state/store when events are received
   - Triggers re-render of dynamic charts and UI elements
6. Implement dynamic chart rendering in the frontend poll view to visualize poll results. Use the project's available charting approach (SVG/Canvas or a chart library included in the repo) to update charts when poll data changes.
7. Ensure optimistic UI updates and reconcile with server updates delivered via SignalR to keep all clients consistent.
8. Implement server-side REST API endpoints (if a server is present) to handle create/edit/delete polls, votes, likes, and comments, and to persist poll state.
9. Implement a SignalR hub on the server that broadcasts poll state changes (votes, likes, comments, poll lifecycle events) to all connected clients.
10. Add input validation and basic error handling on both client and server for operations like voting, creating polls, and posting comments.
11. Test real-time behavior by opening multiple clients, performing voting/liking/commenting actions, and verifying immediate synchronized updates across clients and charts.

## API Endpoints (Optional)
- Endpoint: /api/polls
  - Method: GET
  - Description: Retrieve a list of polls

- Endpoint: /api/polls
  - Method: POST
  - Description: Create a new poll

- Endpoint: /api/polls/:id
  - Method: GET
  - Description: Retrieve a single poll by ID

- Endpoint: /api/polls/:id
  - Method: PUT
  - Description: Edit/update a poll

- Endpoint: /api/polls/:id
  - Method: DELETE
  - Description: Delete a poll

- Endpoint: /api/polls/:id/vote
  - Method: POST
  - Description: Submit a vote for a poll option

- Endpoint: /api/polls/:id/likes
  - Method: POST
  - Description: Register a like for a poll

- Endpoint: /api/polls/:id/comments
  - Method: GET
  - Description: Retrieve comments for a poll

- Endpoint: /api/polls/:id/comments
  - Method: POST
  - Description: Add a comment to a poll

Note: Real-time broadcasts for votes, likes, comments, and poll lifecycle events are handled by the SignalR hub. The frontend should connect to the hub and subscribe to events that mirror the above operations.
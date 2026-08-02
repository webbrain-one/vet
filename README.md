

# Vet

**Never buy products from an unverified vendor again.**

Vet is a full-stack web application designed to help users verify vendors before making purchases. Built as a `pnpm` monorepo, it combines a modern React frontend with a lightweight Hono backend, offering a fast and scalable architecture.

## 🛠️ Tech Stack

- **Frontend:** React 19, Vite, TypeScript, Tailwind CSS v4
- **Backend:** Hono, Node.js, TypeScript
- **Package Manager:** pnpm (Workspace Monorepo)
- **Styling & Fonts:** Tailwind CSS, PP Editorial New

## 📦 Installation

1. Ensure you have **Node.js** and **pnpm** installed on your machine.
2. Clone the repository and navigate into it:
   ```bash
   git clone https://github.com/adeleke5140/vet.git
   cd vet
   ```
3. Install all workspace dependencies:
   ```bash
   pnpm install
   ```

## 💻 Usage

The project is structured as a monorepo with separate apps for the frontend and backend. You can run them independently:

### Start the Frontend
```bash
pnpm start:web
```
The React application will be served via Vite, typically available at `http://localhost:5173`.

### Start the Backend
```bash
pnpm start:server
```
The Hono API server will start and listen on `http://localhost:3000`.

### Run Both Concurrently
You can run both servers simultaneously using terminal multiplexers or tools like `concurrently` (requires installation). Alternatively, open two terminal windows and run the commands above in parallel.

## 📁 Project Structure

```
vet/
├── apps/
│   ├── vet-web/      # React + Vite frontend
│   └── vet-server/   # Hono + Node.js backend
├── package.json      # Root monorepo configuration
└── pnpm-workspace.yaml
```

## 🔑 Authentication

The platform integrates with Instagram OAuth, allowing users to securely sign in and manage their verification activity.

## 📜 Available Scripts

| Command | Description |
|---------|-------------|
| `pnpm install` | Install dependencies for all workspace packages |
| `pnpm start:web` | Launch the frontend development server |
| `pnpm start:server` | Launch the backend development server |
| `pnpm build` | Build the frontend for production deployment |

## 🤝 Contributing

Contributions are welcome! Please open an issue or submit a pull request for any improvements, bug fixes, or new features.

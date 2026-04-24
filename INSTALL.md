# Installation Guide

OmniTruth Analyzer v9.0 is structured as a modern web application built with [Vite](https://vitejs.dev/). Follow these steps to unleash the absurdity on your local machine.

## Prerequisites

- [Node.js](https://nodejs.org/) (v16+ recommended)
- The Node Package Manager (`npm`) which comes standard with Node.js.

## Running Locally

1. **Open your Terminal**
   Ensure your command line is open and navigating exactly into the project directory (`fake pune company`).

2. **Install the Dependencies**
   Vite requires a few packages to do its magic. Install them by running:
   ```bash
   npm install
   ```

3. **Start the Development Server**
   To boot up the application, type:
   ```bash
   npm run dev
   ```

4. **Access the Application**
   Vite will provide a local URL in the console (usually `http://localhost:5173/`). Click it or copy-paste it into your favorite web browser to test out the Analyzer.

## Building for Production

If you want to package this masterpiece for deployment across the multiverse:
```bash
npm run build
```
This will bundle files under a newly created `dist/` folder, which can be deployed to any static host.

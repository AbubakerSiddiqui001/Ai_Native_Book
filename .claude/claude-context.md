# AI-Native Book Development Guidelines

Auto-generated from all feature plans. Last updated: 2025-12-20

## Active Technologies

- JavaScript/React for UI components
- Docusaurus for documentation hosting
- CSS Modules for component styling
- Node.js 18+ for build processes
- Glass-morphism UI design (backdrop-filter, rgba backgrounds)

## Project Structure

```text
ai_frontend/
├── src/
│   ├── components/
│   │   └── Chatbot/
│   │       ├── Chatbot.jsx          # Main chatbot component
│   │       └── Chatbot.module.css   # Styling with glass-morphism
│   └── pages/
└── docusaurus.config.js
```

## Commands

- `npm run build` - Build the Docusaurus site
- `npm run start` - Start development server
- `npm run serve` - Serve built site locally

## Code Style

- Use React hooks for state management
- Implement CSS modules for scoped styling
- Use glass-morphism effects with backdrop-filter and rgba backgrounds
- Ensure responsive design with media queries
- Implement smooth animations with CSS transitions and transforms
- Follow accessibility best practices (reduced motion support, proper focus)

## Recent Changes

- Chatbot UI Component: Implemented frontend-only chatbot with floating icon, glass-morphism design, responsive layout, and smooth animations
- Hero Button: Fixed navigation to ROS 2 Textbook Module, updated styling and positioning
- Glass-morphism: Applied throughout site with consistent styling and theme support

<!-- MANUAL ADDITIONS START -->
<!-- MANUAL ADDITIONS END -->
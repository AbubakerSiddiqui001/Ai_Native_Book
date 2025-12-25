# Quickstart: Chatbot UI Component

## Installation

The chatbot component is already built and integrated into the existing Docusaurus project. No additional installation is required.

## Usage

1. Import the component in any React page or layout:
   ```javascript
   import Chatbot from '@site/src/components/Chatbot/Chatbot';
   ```

2. Add the component to your JSX:
   ```jsx
   <Chatbot />
   ```

## Features

- **Floating Bot Icon**: Appears at bottom-right of screen on all devices
- **Glass-morphism Design**: Modern translucent UI with blur effects
- **Responsive Layout**: Works on desktop, tablet, and mobile
- **Message Bubbles**: Distinct styling for user and bot messages
- **Smooth Animations**: Subtle transitions for all interactions
- **Auto-scroll**: Automatically scrolls to latest message
- **Dark Mode Support**: Adapts to both light and dark themes

## Customization

The component can be customized by modifying:
- `ai_frontend/src/components/Chatbot/Chatbot.module.css` - Styling and animations
- `ai_frontend/src/components/Chatbot/Chatbot.jsx` - Behavior and logic

## Integration

The component can be added to any page or layout in the Docusaurus project. It's designed to work alongside existing components without conflicts.

## Browser Support

- Chrome 94+
- Firefox 93+
- Safari 15+
- Edge 94+

*Note: Glass-morphism effects require modern browser support for `backdrop-filter` property.*
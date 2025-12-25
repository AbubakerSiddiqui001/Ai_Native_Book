# Data Model: Chatbot UI Component

## Entities

### Message
- **id**: number (unique identifier for each message)
- **text**: string (content of the message)
- **sender**: string (either 'user' or 'bot' to distinguish message types)
- **timestamp**: Date (optional, for future enhancement)

### ChatState
- **isOpen**: boolean (whether the chat panel is open or closed)
- **messages**: array of Message objects (list of all messages in the conversation)
- **inputValue**: string (current value in the input field)

## Relationships
- Each ChatState contains multiple Message objects
- Messages are ordered chronologically in the messages array

## Validation Rules
- Message text must not be empty when sending
- Sender must be either 'user' or 'bot'
- Message id must be unique within the conversation

## State Transitions
- isOpen: false → true (when bot icon is clicked to open)
- isOpen: true → false (when close button is clicked)
- inputValue: changes as user types in the input field
- messages: array grows as new messages are added
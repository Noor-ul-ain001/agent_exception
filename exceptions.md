" OpenAI Agents SDK – Exceptions & Error Handling Explained Simply "

When building with the Agents SDK, things don’t always go smoothly. Understanding exceptions is key to debugging faster and building reliable agents. Here’s a breakdown 👇

🔹 AgentsException (Base Class)
 Every agent-related error inherits from this. Catching it means you can handle all agent-specific errors in one place.

🔹 MaxTurnsExceeded
 Happens when the agent exceeds the maximum allowed conversation turns.
 Think of it as your agent getting stuck in a loop or needing more steps than the system allows.

🔹 ModelBehaviorError
 Occurs when the model behaves in unexpected ways:
Produces invalid JSON
Uses a tool that doesn’t exist
Breaks the schema you defined

🔹 UserError
 This one’s on the developer. It appears when the SDK is misused — for example, using an invalid model name, passing the wrong data type, or incorrectly defining an output schema.

🔹 InputGuardrailTripwireTriggered
 Raised when user input violates safety rules.
 Examples: toxic language, hate speech, violent prompts, or sharing personal data.

🔹 OutputGuardrailTripwireTriggered
 Raised when the agent’s output violates safety rules.
 Examples: biased or harmful responses, private info leaks, or producing disallowed content.

🔹 TimeoutError
 Raised when the model or agent takes too long to respond.
 Usually caused by network delays, a stuck API call, or an overly complex query.

🔹 ToolExecutionError
 Raised when an external tool or function fails.
 For example: an API crash, unavailable external service, or invalid input passed to a tool.

⚡ Debugging Tip:
 Whenever an error happens, the SDK also captures detailed context through RunErrorDetails:
What type of error happened
The full error message
User input that triggered it
Step number in the conversation
Timestamp for tracking

Shlen Box

A private space for difficult conversations.

Shlen Box is a self-hosted, AI-assisted communication platform designed for two people navigating complex interpersonal conversations, differing communication styles, and recurring misunderstandings.

Unlike conventional messaging applications, Shlen Box introduces an opportunity for reflection between writing a message and sending it, without taking away either person’s autonomy, voice, or ability to establish boundaries.

Philosophy

Effective communication should not require someone to fundamentally change who they are.

Shlen Box is built around several principles:

* Directness is not hostility.
* Emotional expression is not inherently harmful.
* Boundaries do not require apologies or justification.
* Understanding does not require agreement.
* Neutrality does not mean assigning equal blame.
* Taking time to regulate is a legitimate communication need.
* Neurodivergent communication styles are not inherently deficient.

The application is designed to accommodate differences in communication and information processing, including those associated with autism and ADHD.

Features

Structured Conversations

Organize discussions into dedicated topics rather than allowing unrelated issues to accumulate within a single conversation.

Topics can include parenting, household responsibilities, finances, relationships, plans, and shared decisions.

AI Communication Coach

An integrated Claude-powered coach privately reviews messages before they are sent.

Rather than simply evaluating tone, the coach identifies potential conversational problems, including:

* Unanswered questions
* Topic shifting
* Misrepresentation of another person’s statements
* Circular arguments
* Sarcasm and contempt
* Personal attacks
* Unsupported assumptions about intentions

When a potential issue is identified, the coach explains its observations and offers alternative wording while preserving the author’s meaning, emotional expression, and boundaries.

Participants retain control over what they send.

Message Interpretation

Participants can request private assistance understanding a received message, identifying its central point, recognizing direct requests, and formulating clarifying questions.

The coach is instructed not to speculate about hidden motives or assign psychological diagnoses.

Guided Message Composition

An optional guided writing process helps translate complicated thoughts and experiences into organized messages by considering:

1. What happened?
2. How did it affect you?
3. What do you need the other person to understand?
4. What would you like to happen next?

Shared Understanding

Conversation summaries distinguish between:

* Individual perspectives
* Unresolved disagreements
* Open questions
* Mutually confirmed agreements

A point is only marked as agreed when both participants confirm it.

Communication Pauses

Either participant can initiate a temporary pause in ordinary messaging.

Pauses expire automatically, allowing time for reflection and emotional regulation while preserving access to a separate urgent logistics channel.

Additional Features

* Invitation-based, two-person access
* Passkey authentication, including supported biometric sign-in
* Photo, video, and file attachments
* Read receipts
* Push notifications
* Private, device-local drafts
* Installable mobile web application

Privacy and Security

Shlen Box is designed for self-hosting and restricted access.

* Unsent drafts are stored locally on the user’s device.
* Drafts submitted for coaching are not retained or logged by the application server.
* Push notifications do not include message content.
* Passkey authentication stores public keys rather than biometric data.
* Participants can delete their own messages.
* Deleting entire conversation topics requires mutual confirmation.
* AI usage is subject to a configurable monthly spending cap.

When AI coaching is enabled, relevant conversation context is transmitted to Anthropic for processing, with participant names replaced by generic identifiers. Other identifying details may still appear in message content.

Shlen Box does not claim to provide end-to-end encryption. Server administrators and retained backups must be considered when evaluating privacy.

Technical Architecture

Component	Technology
Frontend	HTML, CSS, JavaScript
Backend	Node.js
Database	SQLite
AI integration	Anthropic Claude
Authentication	WebAuthn / SimpleWebAuthn
Notifications	Web Push
Mobile experience	Progressive Web App
Testing	Node.js Test Runner

Getting Started

Requirements

* Node.js 22.13 or newer
* npm
* Anthropic API key (optional)

Clone the repository:

git clone https://github.com/colleenemaccallum/shlen-box.git
cd shlen-box
npm install
npm start

The application runs locally at:

http://localhost:8080

Without an Anthropic API key, the application uses a basic rule-based communication coach.

Configuration

Variable	Description
PORT	Server port
HOST	Server listening address
ORIGIN	Application URL
SECURE	Enables secure cookies when using HTTPS
SHLEN_DB	Database file location
SHLEN_FILES	Attachment storage directory
ANTHROPIC_API_KEY	Enables AI-assisted coaching
AI_CAP_USD	Monthly AI spending limit, default $10
CONTACT	Notification service contact information

An Anthropic API key can also be configured through the application’s settings.

Development

Run automated tests:

npm test

The repository also includes AI evaluation cases covering conversational structure, message interpretation, wording, and safety-related responses.

Live AI evaluations require an API key and may incur charges.

Project Structure

shlen-box/
├── public/     Mobile web interface
├── server/     API, database and AI coaching
├── test/       Automated application tests
├── eval/       AI evaluation framework
└── deploy/     Deployment and update scripts

Scope and Limitations

Shlen Box is a communication aid, not a therapist, mediator, diagnostic tool, or authority on the validity of someone’s experiences.

AI-generated suggestions can be inaccurate or incomplete. The application is not intended to resolve abuse, coercion, threats, or emergencies.

The goal is not perfect communication. It is to create conditions in which both people have a better opportunity to be understood.
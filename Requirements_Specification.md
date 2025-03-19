# 1. Functional Requirements
What the system should do.

## User Management
- Users should be able to sign up, log in, and log out.
- Users should be able to update their profile information.
- Users should be able to delete their account.
## Node Management
- Users should be able to create nodes by entering a name (e.g., "Chicago").
- When creating a node, the system should retrieve attributes from Wikidata.
- If no data is found in Wikidata, the user should manually enter attributes.
- If data is found in Wikidata, the user still should be able to manually enter attributes.
- Users should be able to edit node attributes.
- Users should be able to delete nodes.
- The name of nodes should be able to be seen on the node like "Chicago" written just above a node.
## Connecting Nodes
- Users should be able to connect two existing nodes.
- While connecting nodes, users must define the relationship (e.g., "Emily was born in Chicago").
- Users should be able to edit the relationship between connected nodes.
- Users should be able to delete a connection between two nodes.
## Discussion Page
- Users should be able to create posts in discussion pages.
- Users should be able to edit their posts and comments.
- Users should be able to delete their and anyone's posts.
## Search & Navigation
- Users should be able to search discussion posts.
## Data Integrity & Moderation
- There should be a single type of user that is "regular user" where each user is able to use all functionalities. 

# 2. Non-Functional Requirements
System constraints and performance expectations.

## Performance
- Wikidata queries should be cached to avoid excessive API calls.
- The system should handle at least 100 concurrent users smoothly.
## Scalability
- The backend should support horizontal scaling using Docker & Kubernetes.
## Security
- Rate-limiting should be enforced to prevent API abuse.
## Reliability
- If Wikidata is unavailable, the system should gracefully handle failures and allow manual entry.
- The system should support database backups and restore functionality. **(?)**
## Maintainability
- The system should be modular, allowing easy updates and feature additions.
- Logs should be maintained for monitoring errors and debugging.
- The frontend and backend should be containerized using Docker. **(?)**
## Usability
- The UI should be minimal but functional for easy node creation and connection.
- Error messages should be clear and actionable.
- Users should be guided when creating nodes, relationship between nodes, post on discussion page.
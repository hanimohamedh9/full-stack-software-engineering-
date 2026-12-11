Core Platform Design Document

1. User Stories

1. As a user, I want to register an account so that I can access the platform.
2. As a user, I want to log in securely so that I can use my account.
3. As a user, I want to create a community so that people with similar interests can connect.
4. As a user, I want to view all available communities so that I can discover groups.
5. As a user, I want to search for communities by name so that I can find relevant groups.
6. As a user, I want to join a community so that I can participate in discussions.
7. As a community member, I want to create posts so that I can share information.
8. As a community member, I want to comment on posts so that I can interact with others.

2. Roles

Platform-Level Roles

- Admin: Manages the entire platform, users, communities, and platform settings.
- Moderator: Helps maintain platform rules and monitors user activities.

Community-Level Roles

- Admin: Creates and manages a community, manages members, and controls community settings.
- Moderator: Monitors discussions and ensures community rules are followed.
- Member: Joins communities, creates posts, comments, and participates in discussions.

3. Entities

1. User

- id: Unique user identifier.
- name: User's full name.
- email: User's email address.
- password: Hashed user password.
- createdAt: Account creation date.

2. Community

- id: Unique community identifier.
- name: Community name.
- description: Community description.
- type: Community category or type.
- createdAt: Community creation date.

3. Membership

- id: Unique membership identifier.
- userId: ID of the user.
- communityId: ID of the community.
- role: User's role in the community.
- joinedAt: Date the user joined.

4. Post

- id: Unique post identifier.
- userId: ID of the user who created the post.
- communityId: ID of the community.
- content: Post content.
- createdAt: Post creation date.

5. Comment

- id: Unique comment identifier.
- postId: ID of the post.
- userId: ID of the user who wrote the comment.
- content: Comment content.
- createdAt: Comment creation date.

4. API

Method| Endpoint| Description
GET| /api/communities| Get all communities
GET| /api/communities?search=name| Search communities by name
GET| /api/communities/:id| Get a community by ID
POST| /api/communities| Create a new community

API Behaviour

- GET /api/communities returns all communities.
- The optional search query filters communities by name.
- GET /api/communities/:id returns one community or a 404 error if it does not exist.
- POST /api/communities creates a new community and returns the created community.

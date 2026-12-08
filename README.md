# 🌾 FarmKonnect

FarmKonnect is a social communication platform designed for farmers and agricultural communities to connect, share knowledge, and collaborate digitally.
It enables users to post updates, follow others, chat in real time, form groups, and receive personalized suggestions based on location.

## 🚀 Features

### 👤 User & Profile

- User registration and authentication (JWT based)
- Profile management (name, bio, district, profile picture)
- Email verification
- Profile statistics (posts, followers, following)

### 🤝 Social Connections

- Follow / Unfollow users
- Followers & following count
- User suggestions (based on district and activity)
- Notifications for follow actions

### 📝 Posts & Feed

- Create, edit, and delete posts
- Like and save posts
- Personalized feed
- Post count per user

### 💬 Chat & Groups

- One-to-one chat
- Group chat functionality
- Add / remove group members
- Real-time messaging using WebSocket
- Online / last-seen presence

### 📞 Audio / Video Calls

- WhatsApp-style audio & video calling
- WebRTC integration
- Incoming call popup
- Accept / reject call flow

### 🔔 Notifications

- Event-driven notification processing using Apache Kafka.
- Automatically generates notifications when a user follows another user.
- Consumes follow events published by the Follow/User Service.
- Stores notification records in MongoDB.
- Maintains notification details, including sender, recipient, notification type, message, read status, and creation timestamp.
- Separates notification processing from the main user-following workflow through asynchronous communication.
  
## Microservice Architecture

FarmKonnect is built using a microservice architecture for scalability and maintainability.
Backend Services

  auth-service → Authentication & JWT

  user-service → User profiles, followers, suggestions

  post-service → Posts, likes, saves

  chat-service → Messaging, groups, presence, WebSocket

  notification-service → Notifications

  story-service → Stories

  api-gateway → Central request routing

  eureka-server → Service discovery

### 🔔 Notification Service

The Notification Service is responsible for managing user notifications in FarmKonnect. It follows an event-driven architecture using **Apache Kafka** to process notification events asynchronously.

### Responsibilities

- Listens for follow events published by the User Service through Kafka.
- Identifies the user who initiated the follow action and the user who receives the notification.
- Creates a notification record when a follow event is consumed.
- Stores notification data in MongoDB.
- Maintains notification information such as sender ID, recipient ID, notification type, message, read status, and creation timestamp.

### Event-Driven Workflow

1. User A follows User B.
2. The User Service publishes a follow event to a Kafka topic.
3. The Notification Service consumes the event asynchronously.
4. The consumer extracts the sender and recipient information.
5. A notification document is created and saved in MongoDB.

### Why Kafka?

Kafka enables asynchronous communication between microservices. The User Service does not need to wait for notification processing to finish before completing the follow operation.

This approach provides:

- Loose coupling between services.
- Independent notification processing.
- Reliable event storage and consumption.
- Better scalability as notification traffic increases.

### Technology Used

- Apache Kafka – Event publishing and consumption.
- Spring Boot – Notification service implementation.
- MongoDB – Notification persistence.

## Communication

    REST APIs (client ↔ services)
    gRPC (service ↔ service)
    WebSocket (real-time chat & presence)

## 🖥️ Tech Stack

  ### Frontend

      React (Vite)
      Redux Toolkit
      Tailwind CSS
      WebSocket
      WebRTC
      Fetch API

  ### Backend

      Java 17
      Spring Boot
      Spring Security (JWT)
      Spring Data JPA
      Spring Cloud Gateway
      gRPC
      WebSocket (STOMP)

  ### Database & Infra

      MySQL
      MongoDB
      Redis (presence, caching)
      Docker & Docker Compose

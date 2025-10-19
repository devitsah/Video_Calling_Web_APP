# Video Calling Web Application

A feature-rich, real-time video conferencing platform built with modern web technologies. Experience seamless video calls with advanced collaboration features.

![Video Calling App](https://img.shields.io/badge/Video-Calling-blue)
![Next.js](https://img.shields.io/badge/Next.js-15.0-black)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-blue)
![License](https://img.shields.io/badge/License-MIT-green)

## 🚀 Live Demo

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-Visit_Site-brightgreen)](https://your-app-url.vercel.app)

## 📸 Screenshots

| Dashboard | Meeting | Schedule |
|-----------|---------|----------|
| ![Dashboard](screenshots/dashboard.png) | ![Meeting](screenshots/meeting.png) | ![Schedule](screenshots/schedule.png) |

## ⚙️ Tech Stack

- **Framework:** [Next.js 15](https://nextjs.org/)
- **Language:** [TypeScript](https://www.typescriptlang.org/)
- **Authentication:** [Clerk](https://clerk.com/)
- **Video SDK:** [getStream](https://getstream.io/)
- **UI Components:** [shadcn/ui](https://ui.shadcn.com/)
- **Styling:** [Tailwind CSS](https://tailwindcss.com/)
- **Real-time Communication:** [WebRTC](https://webrtc.org/)

## 🔋 Features

### 🔐 Authentication & Security
- **Secure Authentication:** Implemented using Clerk with social sign-on and email/password
- **Authorization:** Role-based access control and permissions
- **Data Privacy:** End-to-end encrypted communications

### 🎯 Meeting Management
- **New Meeting:** Instant meeting creation with device configuration
- **Personal Room:** Dedicated personal meeting space with unique permanent link
- **Join via Link:** Easy meeting participation with shareable links
- **Schedule Meetings:** Plan future meetings with detailed configuration
- **Meeting History:** Access past meetings with metadata and recordings

### 🎥 Meeting Controls
- **Media Controls:** Mute/unmute audio, enable/disable video
- **Screen Sharing:** Share your entire screen or specific applications
- **Recording:** Record meetings for later review
- **Reactions:** Express with real-time emoji reactions
- **Layout Options:** Grid view, speaker focus, and participant list
- **Participant Management:** 
  - Pin participants
  - Mute/unmute individuals
  - Block participants
  - Control video sharing permissions

### 📊 Meeting Experience
- **Real-time Chat:** Text messaging during video calls
- **Meeting Recording:** Capture and store meeting sessions
- **Upcoming Meetings:** Schedule and manage future meetings
- **Past Meetings:** Access meeting history and recordings
- **Exit Options:** Leave meeting or end for all participants

### 🎨 User Experience
- **Responsive Design:** Optimized for all devices and screen sizes
- **Modern UI:** Clean, intuitive interface with dark/light mode
- **Accessibility:** WCAG compliant components
- **Performance:** Optimized for low latency and high quality

## 🛠 Installation & Setup

### Prerequisites
- Node.js 18+ 
- npm or yarn
- Clerk account
- getStream account

### Environment Variables
Create a `.env.local` file:
```env
# Clerk Authentication
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=pk_test_xxxxxxxxxxxx
CLERK_SECRET_KEY=sk_test_xxxxxxxxxxxx
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up

# Stream Video
NEXT_PUBLIC_STREAM_API_KEY=xxxxxxxxxx
STREAM_SECRET_KEY=xxxxxxxxxxxxxxxxxxxxxxxx

# Next.js
NEXTAUTH_URL=http://localhost:3000
NEXTAUTH_SECRET=your-secret-here
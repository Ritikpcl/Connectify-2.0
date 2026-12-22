# Connectify 2.0

A responsive full-stack MERN social media app, the second version of [Connectify](https://github.com/Ritikpcl/Connectify). Share posts, follow friends, and create AI-generated images with Stable Diffusion, on desktop or mobile.

![React](https://img.shields.io/badge/React-17-61DAFB?logo=react&logoColor=white)
![Redux](https://img.shields.io/badge/Redux-4-764ABC?logo=redux&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-Express_4-339933?logo=node.js&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-Mongoose_6-47A248?logo=mongodb&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging_Face-Stable_Diffusion-FFD21E?logo=huggingface&logoColor=black)

**Live demo:** https://connectify-2-0.vercel.app

## Features

- **Authentication**: register with an email address and password, then log in. Passwords are hashed with bcrypt, sessions use JWT, and errors show as alert toasts.
- **Posts**: create text or image posts, like or unlike them, and delete your own after a confirmation dialog. Posts show relative timestamps such as "5 mins ago".
- **Timeline**: your own posts plus posts from people you follow, newest first (MongoDB `$lookup` aggregation).
- **Profiles**: view any user's profile and posts, follow or unfollow from their profile card, edit your info and photos, change your password, or delete your account (which also deletes your posts).
- **Friends**: "People you may know" list and live user search.
- **AI image generation**: turn a text prompt into an image with Stable Diffusion v1.5 (Hugging Face Inference API), preview it and post it to your feed.
- **Responsive design**: a full three-column layout on desktop and a hamburger menu with separate Feed, Friends, AI ImageGen and Trending pages on smaller screens.
- **Image hosting**: uploads go through the API (Multer) to Cloudinary.

## What's new compared with Connectify (v1)

| Area | Connectify (v1) | Connectify 2.0 |
| --- | --- | --- |
| Layout | Desktop-only three-column layout | Responsive: a `useWindowWidth` hook switches to a hamburger menu (`HamMenu`) below 1130px |
| Routing | `/home`, `/auth`, `/profile/:id` | Adds `/friends`, `/ImageGen` and `/trending` pages for mobile |
| AI images | RapidAPI image synthesizer (submit a job, then poll after 10s) | Hugging Face Stable Diffusion v1.5 (one request), with a progress dialog |
| API URL | Hard-coded `http://localhost:5000` | Configurable through `REACT_APP_DOMAIN`; `_redirects` for SPA routing |
| Account | Edit profile only | Change password and delete account; the server also deletes all of the user's posts |
| Profile page | Shows the timeline filtered on the client | Fetches the viewed user's own timeline; follow or unfollow directly from the profile |
| UX feedback | Plain text "Loading..." and no confirmations | `react-loading` spinners, SweetAlert2 confirmations for logout, post delete and account delete, error toasts |
| Sign-up | Any username | Email-format validation |
| Sessions | JWT expires in 1 hour | JWT expires in 1 day |
| Server | Debug logs; delete checks `currentUserId` and `currentUserAdmin` sent by the client | Logs cleaned up; delete checks the user id taken from the JWT; unused `isAdmin` field removed; password hashed only after the duplicate-user check |
| Composer | Placeholder Video, Location and Schedule buttons | Placeholder buttons removed for a cleaner composer |

## Tech stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 17, Redux 4 + Redux Thunk, React Router 6, Mantine 4, Axios, SweetAlert2, react-loading |
| Backend | Node.js, Express 4, Mongoose 6, JSON Web Token, bcrypt, Multer, Cloudinary SDK |
| AI | Hugging Face Inference API (`runwayml/stable-diffusion-v1-5`) |
| Database | MongoDB |
| Deployment | Vercel (client and `server/vercel.json`) |

## Project structure

```
Connectify-2.0/
├── client/                 # React app (Create React App)
│   ├── public/             # index.html, _redirects
│   └── src/
│       ├── actions/        # Redux thunks
│       ├── api/            # Axios modules (base URL from REACT_APP_DOMAIN)
│       ├── components/     # Post, PostShare, HamMenu, ImageGenerate, ProfileCard, ...
│       ├── pages/          # Auth, Home, Profile, Friends, ImageGen, Trend
│       ├── reducers/
│       ├── store/
│       └── useWindowWidth.js
└── server/                 # Express REST API
    ├── controllers/
    ├── middleware/         # JWT auth middleware
    ├── models/             # User and Post schemas
    ├── routes/             # /auth, /user, /posts, /upload
    └── index.js
```

## Getting started

### Prerequisites

- Node.js 16+ and npm
- MongoDB (local or Atlas), a Cloudinary account and a Hugging Face access token

### 1. Clone

```bash
git clone https://github.com/Ritikpcl/Connectify-2.0.git
cd Connectify-2.0
```

### 2. Environment variables

`server/.env`

| Variable | Description |
| --- | --- |
| `PORT` | Port for the API, for example `5000` |
| `MONGODB_CONNECTION` | MongoDB connection string |
| `JWTKEY` | Secret used to sign JWTs |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name |
| `CLOUDINARY_API_KEY` | Cloudinary API key |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret |

`client/.env`

| Variable | Description |
| --- | --- |
| `REACT_APP_DOMAIN` | Base URL of the API, for example `http://localhost:5000` |
| `REACT_APP_IMAGE_GEN_API` | Hugging Face access token for image generation |

### 3. Run

```bash
# backend
cd server
npm install
npm start          # nodemon index.js

# frontend (in a second terminal)
cd client
npm install
npm start          # http://localhost:3000
```

## API endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/auth/register` | Register and return a JWT |
| POST | `/auth/login` | Log in and return a JWT |
| GET | `/user` | List all users |
| GET | `/user/:id` | Get a user's profile |
| GET | `/user/search/:query` | Search users by username or name |
| PUT | `/user/:id` | Update your profile or password (auth) |
| DELETE | `/user/:id` | Delete your account and posts (auth) |
| PATCH | `/user/follow/:id` | Follow a user |
| PATCH | `/user/unfollow/:id` | Unfollow a user |
| POST | `/posts` | Create a post |
| GET | `/posts/:id` | Get a post |
| PUT | `/posts/:id` | Update your post |
| DELETE | `/posts/:id` | Delete your post |
| PUT | `/posts/:id/like` | Like or unlike a post |
| GET | `/posts/:id/timeline` | A user's posts plus posts from people they follow |
| POST | `/upload` | Upload an image (multipart field `file`) to Cloudinary |

## Future improvements

- Move the Hugging Face call to the backend so the token never reaches the browser.
- Apply the JWT middleware to every post and follow route.
- Add comments and real-time chat. The nav bar currently links to my separate [Chatify](https://github.com/Ritikpcl/Chatify) app.

## Author

**Ritik Panchal**: [GitHub](https://github.com/Ritikpcl) · [LinkedIn](https://www.linkedin.com/in/ritik-panchal-9444b0240/)

# ShareBill

ShareBill is a mobile app for splitting bills and shared expenses easily and fairly. Groups of people can share a bill, scan the receipt and have the costs split automatically with AI.

![ShareBill logo](./mobile/assets/LogoEmpresa2.png)

**Category:** Personal · Team project built for a hackathon/event
**Status:** Prototype
**Stack:** React Native (Expo 54, Expo Router) · FastAPI · SQLAlchemy · PostgreSQL · Google Gemini · Docker

## Features

- **User accounts**: sign-up and login.
- **Receipt scanning**: a photo of the receipt is analyzed with Google Gemini to extract items and prices.
- **Groups**: create a group and let members join by QR code or group code.
- **Smart split**: each member picks their items and the app computes how much each person owes.
- **Expense dashboard**: bills and payments per group.
- **Virtual wallet** and payment flow, plus a user profile.

## Tech stack

**Mobile**: React Native, Expo, Expo Router, AsyncStorage, Axios, Expo Camera (QR scanning and photos), Linear Gradient.

**Backend**: FastAPI, SQLAlchemy, PostgreSQL, Google Gemini (receipt analysis), Pillow (image processing), qrcode (QR generation).

**DevOps**: Docker and Docker Compose for the backend and the database.

## Getting started

### Prerequisites

- Docker Desktop (v20.10+)
- Node.js 18 or later and npm
- Expo CLI (`npx expo`)
- Expo Go on a phone, or an iOS simulator / Android emulator

### 1. Environment variables

Create a `.env` file in the project root with `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_DB` and `GEMINI_API_KEY` (a Google AI key).

In `mobile/config.js`, set `LOCAL_IP` to your computer's local network IP (`ipconfig` on Windows, `ifconfig` or `ip addr` on macOS/Linux) so the phone can reach the API.

### 2. Start the backend

```bash
docker-compose up -d
docker ps   # check the containers are running
```

This starts PostgreSQL on `localhost:5432` and the API on `localhost:8000`, with interactive docs at http://localhost:8000/docs.

### 3. Start the mobile app

```bash
cd mobile
npm install
npx expo start            # scan the QR with Expo Go
npx expo start --ios      # iOS simulator
npx expo start --android  # Android emulator
npx expo start --web      # browser
```

## Project structure

```
ShareBill/
├── backend/               # FastAPI API
│   ├── app/
│   │   ├── models/        # SQLAlchemy models (user, group, ticket, item, payment...)
│   │   ├── routes/        # users, groups, tickets, payments
│   │   ├── schemas/
│   │   ├── services/      # Gemini and group logic
│   │   └── main.py
│   ├── Dockerfile
│   └── requirements.txt
├── mobile/                # React Native app (Expo Router)
│   ├── app/
│   │   ├── auth/          # login and register
│   │   ├── admin/         # group owner: scan receipt, members, QR, payment
│   │   ├── user/          # member: pick items, total, waiting room
│   │   └── components/
│   ├── assets/
│   └── config.js          # API URL
└── docker-compose.yml
```

## API endpoints

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/users/signup` | Register a user |
| POST | `/users/login` | Log in |
| POST | `/groups/create` | Create a group |
| GET | `/groups/{group_id}` | Group details |
| GET | `/groups/{group_id}/members` | Group members |
| POST | `/groups/{group_id}/join` | Join a group |
| POST | `/groups/join-by-code` | Join a group by code |
| GET | `/groups/user/{user_id}` | A user's groups |
| POST | `/tickets/procesar` | Upload and process a receipt with AI |
| GET | `/tickets/` | List tickets |
| GET | `/tickets/{ticket_id}` | Ticket details |
| DELETE | `/tickets/{ticket_id}` | Delete a ticket |
| POST | `/payments/add` | Register a payment |

Full documentation: http://localhost:8000/docs

## How to use

1. **Create an account** with your name, email and password.
2. **Create a group**: tap "New group", give it a name and invite members with the QR code.
3. **Scan a receipt**: create a ticket in the group and take a photo; the AI detects items and prices.
4. **Split**: each member selects their items and the app computes each person's total.
5. **Payments**: mark payments as completed and see the group's balance.

## Useful Docker commands

```bash
docker-compose up -d                  # start
docker-compose down                   # stop
docker-compose logs -f fastapi_app    # backend logs
docker-compose logs -f postgres_db    # database logs
docker-compose restart
docker-compose down -v                # remove everything, including volumes
```

## Troubleshooting

- **Backend cannot reach the database**: `docker-compose down && docker-compose up -d`.
- **The phone cannot reach the API**: check `LOCAL_IP` in `mobile/config.js`, that the backend is running (`docker ps`) and that phone and computer are on the same Wi-Fi.
- **QR scanning fails**: check camera permissions and reload the app in Expo Go.

## Credits

Team project built for a hackathon/event, with contributions from several team members. All rights reserved.

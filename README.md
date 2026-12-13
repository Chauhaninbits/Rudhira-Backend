# Rudhira | Blood donation platform

Rudhira is a React and Express application for posting blood requests and donation camps. A recipient request records the requested blood group and location. A camp listing records the organising blood bank and the camp dates. Both use the same [MongoDB request model](backend/models/requestModel.js).

## How a request moves through the app

1. The [React client](src/App.js) uses a [shared API hook](src/hooks/useHook.js) to call the Express server.
2. The [router](backend/routes/userRoutes.js) forwards requests under `/api/users` to the [controller](backend/controllers/userController.js).
3. The [service](backend/services/userService.js) selects the application’s configured blood groups for a lookup. The [repository](backend/repositories/userRepository.js) queries MongoDB once per group and excludes donation camps from these results.

The lookup returns an array of result arrays, one per group. This is a software prototype. Use fictional records for local testing and leave clinical matching decisions to qualified blood-bank staff.

## Local setup

Install Node.js, npm and MongoDB. Start MongoDB locally or use a development database you control.

### 1. Start the API

```bash
git clone https://github.com/Chauhaninbits/Rudhira-Backend.git
cd Rudhira-Backend/backend
npm ci
```

Create `backend/.env` beside `backend/index.js` with these local settings. Keep credentials out of version control.

```dotenv
DB_URL=mongodb://127.0.0.1:27017/rudhira
PORT=5000
```

Run `npm start` from the `backend` directory. For the optional email recovery flow, the Nodemailer configuration reads `USER` and `APP_PASSWORD` for Gmail. If your shell already defines `USER`, explicitly set the intended sender in the server process environment.

### 2. Start the React client

In a second terminal, open the repository root. **Before submitting any forms**, change `BASE_URL` in [src/constants.js](src/constants.js) from the remote address to your local API.

```js
export const BASE_URL = "http://localhost:5000/api"
```

```bash
npm ci
npm start
```

Open [localhost:3000](http://localhost:3000). The root and backend directories each have their own package manifest and lockfile.

## API reference

All paths below are relative to `http://localhost:5000/api/users`.

| Method | Path | Purpose |
| --- | --- | --- |
| POST | `/register` | Create a user account |
| POST | `/login` | Check credentials with bcrypt |
| POST | `/forgotPassword` | Start recovery by email |
| POST | `/updatePassword` | Update a password |
| POST | `/makeProfile` | Store profile details |
| POST | `/makeRequest` | Create a recipient request or donation camp |
| GET | `/getRequests` | Look up recipient requests by blood group |

### Try a local lookup

The current controller reads `bloodGroup` from a JSON body on a GET request. Some HTTP clients omit GET bodies. This example uses curl to supply it explicitly.

```bash
curl -X GET http://localhost:5000/api/users/getRequests \
  -H 'Content-Type: application/json' \
  -d '{"bloodGroup":"O+"}'
```

On an empty database, expect empty result groups. The current controller returns HTTP 201 for this lookup. See the [lookup configuration](backend/const.js) for accepted group keys.

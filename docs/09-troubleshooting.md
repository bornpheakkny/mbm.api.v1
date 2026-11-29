# Troubleshooting

Start with `GET https://mbm-api-v1.onrender.com/api/health`: it shows the mode and which email/SMS provider is active. Most production problems are a Render setting.

| Symptom | Cause | Fix |
|---|---|---|
| First request takes 30–60 s, then works | Render free service was asleep | Normal; wait or retry. A paid plan stays awake |
| Browser: CORS error on every call | The page's address is not in `CORS_ORIGIN` (Render log: `CORS: blocked request from …`) | Add that origin; for Vercel previews use `https://mbm-app-v1-*.vercel.app` |
| Sign-up says "We couldn't send the email right now" (503) | Brevo refused the email or no provider is set (Render log: `❌ Email … rejected` / `not sent`) | Set `BREVO_API_KEY`; `EMAIL_FROM` must be a sender verified in Brevo; read the Brevo reason in the log |
| Code email never arrives, no error | Spam folder, or Brevo delayed it | Check spam and Brevo → Transactional → Logs |
| `/api/health` shows `"mode":"development"` in production | `NODE_ENV` set to `development` on Render | Set `NODE_ENV=production`. In development mode the API reports SMS as available, prints codes to the log instead of failing, and rate limits are 10× looser |
| Phone options show but texts never arrive | Same as above, or Twilio not configured | `NODE_ENV=production`; add the Twilio variables to enable SMS |
| "Text messages are not available right now" | Twilio not configured (production) | Use email, or configure Twilio |
| Twilio rejects texts | Trial account, unverified number, or country not enabled | Verify the number / enable Geo permissions / upgrade |
| Email links open `localhost` | `APP_URL` still `http://localhost:5173` on Render | Set `APP_URL=https://mbm-app-v1.vercel.app` |
| Render deploy fails: `JWT_SECRET` required | Variable missing on the service | Add `JWT_SECRET` (16+ chars) |
| "Session expired. Please log in again." | Password changed/reset elsewhere, account disabled, or `JWT_SECRET` changed | Log in again |
| 429 "Too many requests" / "Please wait Ns" | Rate limit or the 60 s resend cooldown | Wait; limits reset after 15 / 60 min |
| Deleting a category fails (409) | It has transactions | Archive it instead |
| An admin-created account disappeared | Never logged into and unverified for 7 days: removed by the cleanup job | Recreate it; ask the user to log in soon |
| App calls the wrong API | `VITE_API_URL` wrong, or changed without a redeploy | Fix it in Vercel and redeploy |
| Styles missing after renaming classes | Class name not prefixed / not defined | Classes must be `pheakkornyMbm…` and exist in a module or the global primitives |
| Local sign-up tests send real email | `BREVO_API_KEY` set in local `.env` | Run the API with `BREVO_API_KEY="" npm start` |

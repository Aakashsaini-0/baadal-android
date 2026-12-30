# 📱 Baadal for Android

Control Baadal on your PC from your phone. Everything runs on the PC, the phone is only the remote control.

**[⬇ Download Baadal.apk](https://github.com/Aakashsaini-0/baadal-android/releases/latest)** · For your PC: [Baadal for Windows](https://github.com/Aakashsaini-0/baadal-updates)

### Install
1. Download `Baadal.apk` from the link above and open it.
2. If Android asks, allow installing apps from this source.

### Connect on your home Wi-Fi
1. Type `/connect wifi` in Baadal on your PC.
2. In the app choose **Wi-Fi** and enter the username and password that your PC shows.

---

## 🌍 Permanent server: use Baadal from anywhere

Are your phone and PC on the **same Wi-Fi**? Then you do not need a server. Type `/connect wifi` in Baadal, that's all.

Want to reach your PC when you are **away from home**? Set up your own free server. You do it once, and it stays online.

- 💸 **Cost:** free, Cloudflare's free plan is enough
- ⏱ **Time:** about 5 to 10 minutes
- 🧑‍💻 **Coding:** none, you only copy and paste the lines below

### Before you start
1. **Baadal v7.0 or newer** on your PC. The server files come with it, there is nothing extra to download.
2. The **[Baadal app](https://github.com/Aakashsaini-0/baadal-android/releases/latest)** on your phone.

### Step 1: Create a free Cloudflare account
Open [dash.cloudflare.com/sign-up](https://dash.cloudflare.com/sign-up) and enter an email address and a password. Then click the **verification link** in the email you receive.

### Step 2: Install Node.js
Press **Start**, type `cmd` and open **Command Prompt**. (Not PowerShell, it may block these commands.) Paste this line and press Enter:

```bat
winget install OpenJS.NodeJS.LTS
```

When it is finished, **close Command Prompt and open it again**. Skip this step if you already have Node.js.

### Step 3: Go to the server folder
```bat
cd /d "%LOCALAPPDATA%\Programs\Baadal\app\relay"
```

### Step 4: Log in to Cloudflare
```bat
npx wrangler@4 login
```

- If it asks `Ok to proceed? (y)`, type `y` and press Enter.
- Your browser opens. Click **Allow**, then go back to Command Prompt.

### Step 5: Start the server
```bat
npx wrangler@4 deploy
```

- The first time, it asks for a **workers.dev** name. Press `y` and type any short name, for example `my-name`.
- At the end it shows the address of your server. **Copy it:**

```
https://baadal-relay.my-name.workers.dev
```

To check it, open the address in your browser. You should see `Baadal relay is running.` A new address can take a few minutes to work.

### Step 6: Create your account on the PC (right away)
1. In Baadal, type `/connect server`
2. **Server:** the address from step 5
3. **Name:** any name, 3 to 32 characters (a-z, 0-9)
4. **Password:** at least 10 characters
5. Click **Create account**

> ⚠️ **Do this step right away.** Only the **first** account can be created on your server. After that, nobody else can create one.

### Step 7: Connect your phone
1. Open the Baadal app and choose **Permanent server**
2. Enter the same **Server**, **Name** and **Password**, then tap **Sign in**
3. Baadal on your PC asks whether the phone may connect. Click **Allow**

🎉 **Done!** Your phone now connects from anywhere. The PC only has to be on, with Baadal open.

### If something does not work

| What you see | What to do |
|---|---|
| `'npx' is not recognized` | Close Command Prompt and open it again. If it still appears, repeat step 2 |
| `The system cannot find the path specified` | Baadal is not installed, or it is too old. [Install the latest version](https://github.com/Aakashsaini-0/baadal-updates/releases/latest) |
| Deploy asks you to verify your email | Click the link in Cloudflare's email, then repeat step 5 |
| "Your PC did not come" on the phone | Is the PC on? Is Baadal open? Is it signed in with the same account under `/connect server`? |
| "Too many wrong tries" | Wait 15 minutes |
| "This server already has its owner's account" | The account exists already. Use **Sign in**, not Create account |
| You forgot the password | Do step 3, run `npx wrangler@4 delete`, then start again from step 5 |

### Is it safe?
- Everything between your phone and your PC is **encrypted**. The server only passes it on and cannot read it.
- Your password never reaches the server. The server keeps the account name and hashes made from your password and sign-ins. No chats, no log.
- The server runs in **your own** Cloudflare account.

### Free limit
The free plan includes 100,000 requests a day. If you use them up, the server works again after 00:00 UTC. On your home Wi-Fi the phone connects straight to the PC and does not use the server.

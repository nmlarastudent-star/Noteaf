# 🍂 Noteaf

**Noteaf** is a modern, minimal note-taking application designed to help you capture your thoughts effortlessly. Built with a warm **Amber & Light** theme, it provides a distraction-free environment for text, images, and videos.

## 👥 Group Members
* **Leader: Nohnet M. Lara**
* **<b>Members:</b>**
* **Reymar Retada**
* **Christopher Sulit**
* **David Gomez**

## 📱 Project Description
Noteaf is a full-stack mobile application developed using **React Native (Expo)** and **Supabase**. It focuses on a clean User Experience (UX) where aesthetics meet functionality. The app allows users to create rich media notes securely and synchronizes them to the cloud in real-time.

**Key Features:**
* **🎨 Clean Amber UI:** A custom-designed light theme with warm amber accents for a cozy, readable interface.
* **🔐 Secure Auth:** Complete Sign Up and Login system powered by Supabase Authentication.
* **📸 Rich Media:** Attach high-quality images and video loops directly to your notes using Expo Video.
* **☁️ Cloud Storage:** Automatic asset management via Supabase Storage buckets.
* **📝 Full CRUD:** Create, Read, Update, and Delete notes instantly.

## 🛠️ Tech Stack
* **Framework:** React Native (Expo SDK 54)
* **Language:** TypeScript
* **Styling:** NativeWind (Tailwind CSS)
* **Backend:** Supabase (PostgreSQL & Auth)
* **Key Libraries:** * `expo-video` (New Architecture)
  * `expo-image-picker`
  * `expo-file-system`

---

## 🚀 Setup & Installation

Follow these steps to run Noteaf locally.

### 1. Prerequisites
* [Node.js](https://nodejs.org/) (LTS version)
* [Expo Go](https://expo.dev/client) app installed on your phone.
* Git

### 2. Clone the Repository
```bash
git clone <your-repo-link>
cd Noteaf
```
### 3. Environment Secrets

Create a `.env` file in the root directory and add your API keys:

```env
EXPO_PUBLIC_SUPABASE_URL=your_project_url
EXPO_PUBLIC_SUPABASE_ANON_KEY=your_anon_key
```

### 5. Launch the App

```bash
npx expo start
```

* Scan the QR code with **Expo Go** on your phone.
* Or press `a` for Android Emulator / `i` for iOS Simulator.

-----

### 📦 Build Information

This app utilizes **Turbo Modules** and the **New Architecture (Fabric)**.
If creating a production build via EAS, ensure your `app.json` is configured for the new architecture:

```bash
eas build --platform android
```

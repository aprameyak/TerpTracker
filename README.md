# TerpTracker

A schedule analyzer for University of Maryland students.

## Overview

TerpTracker uses PlanetTerp data to predict how hard a schedule will be before you commit to it. It scores the course combination, estimates a realistic GPA and warns about heavy workloads.

## Features

- Survivability score from 1 to 10
- GPA prediction with a realistic range from historical course data
- Warnings for dangerous course combinations and heavy workloads
- Live course data from the PlanetTerp API
- Save, load and export schedules in local storage
- Clerk authentication for personalized schedules
- Classmate finder

## Tech Stack

- **Language:** TypeScript
- **Framework:** Next.js, React, Tailwind CSS
- **Tools:** Clerk, PlanetTerp API, OpenNext for Cloudflare, Wrangler, Vercel Analytics

## Architecture

A Next.js app. Route handlers `app/api/analyze-schedule` and `app/api/course/[courseCode]` fetch and score course data, `app/components/` holds the UI including `ClassmateFinder` and the Clerk wrappers, and `middleware.ts` applies authentication. `SOCIAL_FEATURE_README.md` documents the social features.

## Getting Started

### Prerequisites

- Node.js and npm
- A Clerk application

### Installation

```sh
git clone https://github.com/aprameyak/TerpTracker.git
cd TerpTracker
npm install
```

### Usage

Set `NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY` and the Clerk secret key in `.env.local`, then run:

```sh
npm run dev
```

Live site: https://terptracker.aprameyakannan.com

## License

MIT. See [LICENSE](LICENSE).

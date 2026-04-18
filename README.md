# InternUI-API-Frontend (Portal)

[![Live Status](https://img.shields.io/badge/Status-Live-green?style=flat-square)](https://restcountries.com/v3.1/region/asia)
[![Next.js](https://img.shields.io/badge/Framework-Next.js%2016-black?style=flat-square&logo=next.js)](https://nextjs.org/)
[![Tailwind CSS](https://img.shields.io/badge/CSS-Tailwind%204-06B6D4?style=flat-square&logo=tailwind-css)](https://tailwindcss.com/)

A structured portal for exploring live country data, built with high-performance animations, real-time API fetching, and a clean dashboard interface.

## Overview

InternUI Portal is a web application designed for data visualization and management. The application fetches live data from the REST Countries API (v3.1), focusing on the Asia region, to provide insightful metrics and a searchable inventory.

### Key Features

- **Live Data Pipeline**: Real-time fetching from the REST Countries service with robust error handling.
- **Dynamic Dashboard**: Responsive metrics and statistics for data analysis.
- **Data Inventory**: A structured data table for detailed exploration and filtering.
- **Modern UI**: Clean design system built with Tailwind CSS 4 and smooth transitions.
- **Responsive Layout**: Sidebar-driven architecture optimized for various screen resolutions.

---

## Documentation

This project includes organized documentation to assist developers in understanding the internal architecture and integration patterns.

- **System Architecture**: Detailed overview of the component hierarchy and state management.
- **API Integration**: Specifications on the interaction with the REST Countries API.
- **Styling System**: Documentation regarding custom utility tokens and Tailwind 4 configuration.
- **Contribution Guidelines**: Procedures for feature development and bug reporting.

> [!TIP]
> For a summary of the core development standards, please refer to the [AGENTS.md](./AGENTS.md) documentation.

---

## Tech Stack

- **Framework**: Next.js (App Router)
- **Library**: React 19
- **Styling**: Tailwind CSS v4
- **Language**: TypeScript
- **Data Source**: REST Countries API

---

## Getting Started

### Prerequisites
- Node.js 18.x or higher
- npm or yarn

### Installation

1.  **Clone the repository**:
    ```bash
    git clone https://github.com/Siddh07/InternUI-API-Forntend-.git
    cd InternUI-API-Forntend-
    ```

2.  **Install dependencies**:
    ```bash
    npm install
    ```

3.  **Run the development server**:
    ```bash
    npm run dev
    ```

4.  **Open in browser**:
    Navigate to [http://localhost:3000](http://localhost:3000) to view the application.

---

## Project Structure

```text
├── app/              # Application logic and routing
├── components/       # Interface components
│   ├── Data/         # Data-related UI
│   ├── Layout/       # Structural components
│   └── Ui/           # Base primitives
├── public/           # Static assets
└── types/            # Type definitions
```

---

## License

This project is developed as part of an Internship Task. All rights reserved.

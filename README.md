# PrismBloom - G24V5TD: Cultivating Digital Experiences, One Bloom at a Time 🌸

![PrismBloom Banner](https://via.placeholder.com/1200x400/8B5CF6/FFFFFF?text=PrismBloom+-+Where+Ideas+Blossom)

---

## Table of Contents

*   [About the Project](#about-the-project)
    *   [Vision & Mission](#vision--mission)
    *   [Problem Solved](#problem-solved)
    *   [Why PrismBloom?](#why-prismbloom)
*   [Key Features](#key-features)
    *   [Robust User & Team Management](#robust-user--team-management)
    *   [Dynamic Project Management Suite](#dynamic-project-management-suite)
    *   [Integrated Collaboration Tools](#integrated-collaboration-tools)
    *   [Creative Portfolio & Showcase](#creative-portfolio--showcase)
    *   [Intelligent Notification System](#intelligent-notification-system)
    *   [Advanced Search & Discovery](#advanced-search--discovery)
    *   [Customization & Branding](#customization--branding)
*   [Technologies Used](#technologies-used)
*   [Getting Started](#getting-started)
    *   [Prerequisites](#prerequisites)
    *   [Installation](#installation)
    *   [Environment Variables](#environment-variables)
    *   [Running the Application](#running-the-application)
    *   [Running Tests](#running-tests)
*   [Configuration](#configuration)
*   [Project Structure](#project-structure)
*   [Roadmap (Future Enhancements)](#roadmap-future-enhancements)
*   [Contributing](#contributing)
    *   [How to Contribute](#how-to-contribute)
    *   [Code of Conduct](#code-of-conduct)
*   [License](#license)
*   [Acknowledgements](#acknowledgements)
*   [Contact](#contact)

---

## About the Project

Welcome to **PrismBloom - G24V5TD**, a meticulously crafted, dynamic web application built on the robust Ruby on Rails framework. PrismBloom is designed to be the ultimate digital garden where creative ideas, collaborative projects, and professional portfolios can truly flourish. The internal project code `G24V5TD` signifies our journey through its development, marking each iteration and refinement.

In an increasingly interconnected world, creative professionals, teams, and agencies often grapple with a fragmented ecosystem of tools for project management, communication, and showcasing their work. PrismBloom emerges as a singular, elegant solution, harmonizing these disparate needs into a seamless, intuitive, and visually stunning platform.

### Vision & Mission

Our vision for PrismBloom is to become the leading platform that empowers individuals and teams to **innovate, collaborate, and celebrate their creative achievements** with unparalleled ease and efficiency. We aim to foster a vibrant community where ideas are nurtured from concept to completion, and every success is spotlighted.

Our mission is to provide an all-encompassing, user-centric web application that streamlines complex workflows, enhances team synergy, and offers a beautiful canvas for displaying talent, all while leveraging the power and flexibility of modern web technologies.

### Problem Solved

The modern creative landscape demands agility and integration. The common pain points that PrismBloom addresses include:

*   **Tool Sprawl:** Managing multiple applications for tasks, communication, file sharing, and portfolio management can lead to inefficiencies, context switching, and data silos.
*   **Lack of Integrated Workflows:** Projects often require switching between different platforms, breaking the flow and increasing the risk of miscommunication or missed deadlines.
*   **Ineffective Collaboration:** Generic communication tools often lack context within specific tasks or projects, leading to verbose threads and difficulty tracking decisions.
*   **Subpar Portfolio Presentation:** Many platforms offer limited customization or integrate poorly with project data, making it hard for creatives to showcase their work effectively and dynamically.
*   **Visibility Gaps:** Project managers struggle with real-time insights into project progress, resource allocation, and team activity.

### Why PrismBloom?

PrismBloom stands out by offering a holistic approach:

*   **All-in-One Hub:** From initial concept to final showcase, manage your entire creative lifecycle within a single, elegant platform.
*   **Intuitive UX/UI:** Designed with the user in mind, PrismBloom offers a clean, responsive, and aesthetically pleasing interface that makes complex tasks feel simple.
*   **Rails' Power:** Built on Ruby on Rails, it guarantees stability, security, scalability, and rapid development, ensuring PrismBloom evolves with your needs.
*   **Community Focused:** More than just a tool, it's a platform built to foster connection and collaboration among creative minds.
*   **Growth-Oriented:** With a robust roadmap, PrismBloom is continuously evolving, incorporating the latest technologies and community feedback to deliver cutting-edge features.

---

## Key Features

PrismBloom is packed with features meticulously designed to enhance every aspect of your creative journey and project management needs. Each feature is crafted to be intuitive, powerful, and deeply integrated, providing a seamless user experience.

### Robust User & Team Management

*   **Secure Authentication & Authorization:** Leverages `Devise` for robust user registration, login, password recovery, and secure session management.
*   **Granular Role-Based Access Control (RBAC):** Define specific roles (e.g., Admin, Project Manager, Contributor, Viewer) with distinct permissions, ensuring data integrity and appropriate access levels across projects and resources.
*   **Comprehensive User Profiles:** Customizable profiles allow users to showcase their skills, experience, contact information, and social links. Avatar uploads and personal branding options are available.
*   **Team & Organization Creation:** Create and manage distinct teams or organizations, inviting members with specific roles to collaborate on shared projects.
*   **Invitation System:** Easily invite new users to join your teams and projects via email.

### Dynamic Project Management Suite

*   **Project Lifecycle Management:** Create, update, and archive projects with detailed descriptions, categorizations, start/end dates, budget allocations, and status tracking (e.g., "Planning," "In Progress," "Review," "Completed").
*   **Task Boards (Kanban-style):** Visualize project progress with interactive Kanban boards, allowing drag-and-drop task management across customizable columns (e.g., "To Do," "Doing," "Done").
*   **Detailed Task Management:** Assign tasks to team members, set deadlines, priority levels, add rich-text descriptions, attach files, and track individual task progress.
*   **Milestone Tracking:** Define key project milestones to break down large projects into manageable phases, helping teams stay on track and celebrate achievements.
*   **File & Asset Management:** Securely upload, store, and manage project-related files and assets (`ActiveStorage`), with version control and commenting capabilities.
*   **Activity Feeds:** Real-time activity streams for each project, providing a chronological log of updates, comments, and file changes.
*   **Time Tracking Integration (Planned):** Future integration for logging hours spent on tasks and projects for better resource management and billing.

### Integrated Collaboration Tools

*   **In-Context Discussions:** Comment directly on tasks, projects, and files, keeping conversations relevant and easily accessible. Supports rich text and mentions (`@user`).
*   **Team Workspaces:** Dedicated collaborative spaces for teams to share ideas, documents, and brainstorm.
*   **Live Updates & Presence Indicators (Planned):** See who else is viewing or editing a task/project in real-time.
*   **Markdown Support:** Rich text editing fields throughout the platform support Markdown for enhanced formatting in descriptions and comments.

### Creative Portfolio & Showcase

*   **Personalized Portfolio Pages:** Users can curate their public-facing profiles into stunning portfolios, showcasing their best work and professional journey.
*   **Project Showcase Galleries:** Feature completed projects with high-resolution images, videos, embedded media (e.g., Behance, Vimeo, YouTube links), and detailed case studies.
*   **Tagging & Categorization:** Organize projects and portfolio items with tags and categories for easy discoverability and filtering.
*   **Client Testimonials:** Integrate client testimonials directly into project showcases to build credibility.
*   **Customizable Layouts (Planned):** Options for users to choose different layouts and themes for their portfolio pages.

### Intelligent Notification System

*   **In-App Notifications:** Receive instant alerts for task assignments, project updates, new comments, mentions, and critical deadlines directly within the application.
*   **Email Notifications:** Customizable email alerts for important events, ensuring users stay informed even when not actively using the platform.
*   **Push Notifications (Planned):** Future integration for mobile and desktop push notifications.

### Advanced Search & Discovery

*   **Global Search:** A powerful, indexed search engine allowing users to quickly find projects, tasks, files, users, and teams across the entire platform.
*   **Filtering & Sorting:** Apply various filters and sorting options to lists of projects, tasks, and portfolio items to pinpoint specific information efficiently.

### Customization & Branding

*   **Theme Preferences:** Users can select light or dark mode preferences.
*   **Team Branding (Planned):** Options for teams/organizations to apply their logos, brand colors, and custom domains to their workspace.

---

## Technologies Used

PrismBloom is a testament to the power and elegance of modern web development, built upon a carefully selected stack of robust and scalable technologies:

*   **Ruby on Rails (v7.1.x):** The foundational framework, providing a strong MVC architecture, convention over configuration, and a rich ecosystem for rapid and secure development.
    *   **Ruby (v3.2.x):** The programming language powering Rails.
*   **PostgreSQL (v14.x):** Our chosen relational database, renowned for its reliability, data integrity, and advanced features, ideal for complex data structures.
*   **StimulusJS (v3.x):** A modest JavaScript framework by Basecamp (creators of Rails) for adding sprinkle of interactivity and client-side logic with minimal JavaScript, deeply integrated with Rails.
*   **Tailwind CSS (v3.x):** A utility-first CSS framework for rapidly building custom designs directly in your markup, ensuring a consistent and highly customizable UI.
*   **Webpack & ESBuild:** For bundling and compiling frontend assets, ensuring optimized delivery of JavaScript and CSS.
*   **Devise (v4.x):** A flexible authentication solution for Rails, providing secure user management, authentication, and authorization features out-of-the-box.
*   **Pundit (v2.x):** A lightweight and powerful authorization gem, enabling fine-grained control over user permissions and access policies.
*   **ActiveStorage:** Rails' built-in solution for uploading files to a cloud storage service (like AWS S3, Google Cloud Storage, or Azure Storage) or directly to disk.
*   **Action Text:** Rails' rich text editor, powered by Trix, for beautiful and functional content input.
*   **Sidekiq (v7.x) & Redis:** For efficient background job processing, handling tasks like email notifications, image processing, and data imports asynchronously.
*   **RSpec (v3.x) & Capybara:** The leading testing frameworks for Ruby and Rails, ensuring comprehensive unit, integration, and feature testing.
*   **FactoryBot (v6.x):** A library for creating test data, making testing more efficient and readable.
*   **Faker (v3.x):** A gem for generating realistic dummy data for development and testing.
*   **Kaminari (v1.x):** A simple, clean, and customizable pagination gem.
*   **ImageMagick (or GraphicsMagick via `ImageProcessing`):** For efficient image manipulation, resizing, and optimization for uploaded assets.
*   **Dotenv-Rails:** For managing environment variables in development, keeping sensitive configuration out of version control.
*   **RuboCop:** A static code analyzer (linter) and formatter for Ruby code, ensuring code quality and consistency.
*   **Foreman (or `bin/dev`):** For managing multiple processes (Rails server, Sidekiq, Webpack/ESBuild) in development.

---

## Getting Started

To get PrismBloom up and running on your local machine for development and testing, follow these detailed steps.

### Prerequisites

Ensure you have the following software installed on your system:

*   **Ruby:** Version `3.2.2` or higher. We recommend using a Ruby version manager like `rbenv` or `RVM`.
    ```bash
    ruby -v
    # Expected output: ruby 3.2.2 (or higher)
    ```
*   **Bundler:** The Ruby gem dependency manager.
    ```bash
    gem install bundler
    ```
*   **PostgreSQL:** Version `14.x` or higher. Ensure the PostgreSQL server is running.
    *   On macOS, you can use Homebrew: `brew install postgresql`
    *   On Ubuntu/Debian: `sudo apt-get update && sudo apt-get install postgresql postgresql-contrib`
*   **Node.js:** Version `18.x` or higher.
    *   On macOS, use Homebrew: `brew install node`
    *   On Ubuntu/Debian: `sudo apt-get install nodejs`
*   **Yarn:** A package manager for JavaScript.
    *   `npm install --global yarn` (if you have npm from Node.js)
*   **Git:** For cloning the repository.
    *   `brew install git` (macOS) or `sudo apt-get install git` (Ubuntu/Debian)

### Installation

1.  **Clone the repository:**
    ```bash
    git clone https://github.com/your-username/PrismBloom-G24V5TD.git
    cd PrismBloom-G24V5TD
    ```
    *(Replace `your-username` with the actual repository owner's username or organization name if it's open source, or adjust if it's a private repo you're given access to)*

2.  **Install Ruby dependencies:**
    ```bash
    bundle install
    ```
    This command reads the `Gemfile` and installs all the necessary Ruby gems.

3.  **Install JavaScript dependencies:**
    ```bash
    yarn install
    ```
    This command reads `package.json` and installs all frontend dependencies.

4.  **Database Setup:**
    *   Create the PostgreSQL databases for development and test environments:
        ```bash
        rails db:create
        ```
    *   Run database migrations to set up the schema:
        ```bash
        rails db:migrate
        ```
    *   (Optional but Recommended) Seed the database with initial data (e.g., an admin user, sample projects):
        ```bash
        rails db:seed
        ```
        *This will create an initial admin user with credentials like `admin@prismbloom.com` and `password` for easy initial access. Please check `db/seeds.rb` for exact details.*

### Environment Variables

PrismBloom uses environment variables for sensitive data and configuration.

1.  **Create a `.env` file:**
    Copy the example environment file and rename it.
    ```bash
    cp .env.example .env
    ```
2.  **Edit `.env`:**
    Open the newly created `.env` file in your text editor and fill in the necessary values. Key variables you'll need to configure include:
    *   `DATABASE_URL`: (Usually defaults to `postgresql://localhost:5432/prismbloom_development` if you're running locally with default PostgreSQL setup).
    *   `RAILS_MASTER_KEY`: **Crucial for Rails Encrypted Credentials.** You can generate one with `rails secret`. For development, `rails credentials:edit` will generate one and add it to `config/master.key` if it doesn't exist.
    *   `SECRET_KEY_BASE`: Used for session management. Generate a new one with `rails secret`.
    *   `DEVISE_SECRET_KEY`: Used by Devise for various security features. Generate a new one with `rails secret`.
    *   `DEFAULT_FROM_EMAIL`: The email address used as the sender for system emails (e.g., `no-reply@prismbloom.com`).
    *   `SMTP_USERNAME`, `SMTP_PASSWORD`, `SMTP_ADDRESS`, `SMTP_PORT`, `SMTP_DOMAIN`: Configure these for sending emails (e.g., via Mailgun, SendGrid, or a local SMTP server like Mailhog for development).
    *   `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_REGION`, `AWS_BUCKET` (if using S3 for ActiveStorage, otherwise it defaults to disk storage in development).

    **Important:** Never commit your `.env` file or `config/master.key` to version control! These files are already in `.gitignore`.

### Running the Application

Once everything is set up, you can start the Rails server:

1.  **Start the Rails server:**
    ```bash
    bin/dev
    ```
    This command uses `foreman` (or an equivalent setup) to start the Rails web server (`rails s`), the JavaScript bundler (`yarn build --watch`), and the Sidekiq background worker process concurrently.

2.  **Access in your browser:**
    Open your web browser and navigate to `http://localhost:3000`.

You should now see the PrismBloom welcome page! You can register a new account or log in with the seeded admin credentials.

### Running Tests

To ensure everything is working correctly and to verify any changes you make, you can run the test suite:

```bash
bundle exec rspec
```
This will execute all RSpec tests, providing feedback on the application's functionality and code quality.

---

## Configuration

PrismBloom's configuration is primarily managed through:

*   **Environment Variables (`.env`):** As described in the [Environment Variables](#environment-variables) section, these are critical for sensitive data like API keys, database credentials, and external service configurations.
*   **Rails Encrypted Credentials (`config/credentials.yml.enc`):** For highly sensitive production secrets, Rails provides an encrypted credentials file. You can edit this with:
    ```bash
    EDITOR="nano" rails credentials:edit
    ```
    (Replace `nano` with your preferred text editor, e.g., `code --wait` for VS Code, `vim`, `emacs`). The `config/master.key` file is used to decrypt these credentials.
*   **Rails Configuration Files (`config/application.rb`, `config/environments/*.rb`):** These files handle general application settings, middleware, eager loading, and environment-specific adjustments (e.g., logging levels, caching strategies).
*   **Initializer Files (`config/initializers/*.rb`):** Used to configure individual gems or services at application startup (e.g., `config/initializers/devise.rb` for Devise settings).

When deploying to production, ensure all necessary environment variables are set on your hosting platform (e.g., Heroku Config Vars, DigitalOcean Droplet Environment Variables). The `RAILS_MASTER_KEY` must also be securely set as an environment variable in production to decrypt `credentials.yml.enc`.

---

## Project Structure

PrismBloom adheres largely to the standard Ruby on Rails MVC (Model-View-Controller) architecture, with some additions for clarity and modern frontend development.

```
PrismBloom-G24V5TD/
├── app/                      # Core application code
│   ├── assets/               # CSS, JavaScript (legacy), images, fonts
│   ├── channels/             # Action Cable for WebSockets (real-time features)
│   ├── controllers/          # Handles web requests, interacts with models/views
│   ├── javascript/           # Modern JavaScript (Stimulus, custom JS)
│   ├── jobs/                 # ActiveJob background tasks (Sidekiq)
│   ├── mailers/              # Handles sending emails
│   ├── models/               # Application logic, interacts with database
│   ├── views/                # HTML templates (ERB)
│   ├── policies/             # Pundit authorization policies
│   └── services/             # Plain Old Ruby Objects (POROs) for complex business logic
├── bin/                      # Executable scripts (rails, rake, setup, dev)
├── config/                   # Application configuration (routes, database, environments)
│   ├── initializers/         # Gem and application-specific configurations
│   ├── locales/              # Internationalization (i18n) translation files
│   └── master.key            # Master key for encrypted credentials (gitignore'd)
├── db/                       # Database migrations, schema, and seed data
├── lib/                      # Custom modules, libraries, and utilities
├── log/                      # Application logs
├── public/                   # Static assets
├── spec/                     # RSpec test files (unit, integration, feature)
├── tmp/                      # Temporary files (caches, PIDs)
├── vendor/                   # Third-party code (e.g., packaged gems, frontend libraries)
├── .env.example              # Example environment variables file (gitignore'd)
├── Gemfile                   # Ruby gem dependencies
├── package.json              # JavaScript package dependencies
├── README.md                 # This file
└── ...                       # Other configuration files (.rubocop.yml, .gitignore, etc.)
```

---

## Roadmap (Future Enhancements)

PrismBloom is a living project, and we have an exciting vision for its future. Here are some key enhancements and features we plan to implement:

*   **Advanced Analytics & Reporting:**
    *   Interactive dashboards for project managers to visualize progress, budget vs. actuals, team workload, and key performance indicators.
    *   Customizable reports that can be exported (CSV, PDF).
*   **AI-Powered Features:**
    *   AI-driven task suggestions based on project context and user roles.
    *   Automated categorization and tagging of uploaded assets.
    *   Intelligent risk assessment for projects.
*   **Enhanced Real-time Collaboration:**
    *   WebSockets for live chat within project discussions.
    *   "Who's online" and "typing" indicators.
    *   Co-editing capabilities for simple documents (e.g., READMEs, project briefs).
*   **External Service Integrations:**
    *   Seamless integration with popular tools like Slack, Figma, GitHub, Google Drive, and Dropbox.
    *   Webhooks for custom integrations with external systems.
*   **Mobile Application:**
    *   Dedicated native mobile applications for iOS and Android, offering core functionalities for on-the-go management.
*   **White-Labeling & Enterprise Features:**
    *   Custom domain support, personalized branding, and advanced user management for enterprise clients.
    *   SAML/SSO integration for corporate environments.
*   **Time Tracking & Invoicing:**
    *   Integrated time logging per task/project.
    *   Generate invoices based on tracked time and project budgets.
*   **Version Control for Documents:**
    *   More robust version control system for project files, allowing rollbacks and diff viewing.
*   **Internationalization (i18n):**
    *   Support for multiple languages, making PrismBloom accessible to a global audience.
*   **Gantt Charts:**
    *   Visual representation of project schedules and task dependencies for comprehensive planning.
*   **Resource Management:**
    *   Tools to allocate team members to projects, track availability, and prevent over-allocation.

We welcome feedback and contributions from the community to help us prioritize and develop these features!

---

## Contributing

We wholeheartedly welcome contributions from the community to make PrismBloom even better! Whether you're fixing a bug, adding a new feature, improving documentation, or just providing feedback, your input is invaluable.

### How to Contribute

To contribute to PrismBloom, please follow these guidelines:

1.  **Fork the repository:** Start by forking the `PrismBloom-G24V5TD` repository to your GitHub account.
2.  **Clone your fork:**
    ```bash
    git clone https://github.com/your-username/PrismBloom-G24V5TD.git
    cd PrismBloom-G24V5TD
    ```
3.  **Create a new branch:** For each new feature or bug fix, create a dedicated branch.
    ```bash
    git checkout -b feature/my-new-feature
    # or
    git checkout -b bugfix/fix-issue-123
    ```
4.  **Set up your development environment:** Follow the [Getting Started](#getting-started) instructions to set up PrismBloom locally.
5.  **Implement your changes:**
    *   **Follow coding standards:** Adhere to the existing code style and best practices. We use `RuboCop` to enforce Ruby style. Run `bundle exec rubocop` before committing.
    *   **Write tests:** All new features and bug fixes should be accompanied by appropriate RSpec tests. Ensure existing tests pass. Run `bundle exec rspec`.
    *   **Clear commit messages:** Write descriptive commit messages following the Conventional Commits specification (e.g., `feat: add user profile picture upload`, `fix: correct markdown rendering issue`).
6.  **Push your branch:**
    ```bash
    git push origin feature/my-new-feature
    ```
7.  **Open a Pull Request (PR):**
    *   Go to the original `PrismBloom-G24V5TD` repository on GitHub.
    *   You should see a prompt to open a pull request from your recently pushed branch.
    *   Provide a clear and detailed description of your changes, including why they are necessary and what problem they solve. Reference any related issues.
    *   Ensure all checks (tests, linters) pass.

### Code of Conduct

To foster an open and welcoming environment, we expect all contributors to adhere to our [Code of Conduct](CODE_OF_CONDUCT.md). Please read it carefully.

### Reporting Bugs

If you find a bug, please open an issue on the [GitHub Issue Tracker](https://github.com/your-username/PrismBloom-G24V5TD/issues). Provide as much detail as possible, including steps to reproduce, expected behavior, and actual behavior.

### Feature Requests

Have a brilliant idea for PrismBloom? We'd love to hear it! Open an issue on the [GitHub Issue Tracker](https://github.com/your-username/PrismBloom-G24V5TD/issues) and describe your proposed feature, its benefits, and potential implementation ideas.

---

## License

PrismBloom - G24V5TD is released under the [MIT License](LICENSE.md). This means you are free to use, modify, and distribute the software, provided you include the original copyright and license notice.

---

## Acknowledgements

We are immensely grateful to the open-source community and the creators of the incredible tools and libraries that made PrismBloom possible:

*   The Ruby on Rails Core Team and Community
*   All contributors to Devise, Pundit, ActiveStorage, StimulusJS, Tailwind CSS, Sidekiq, RSpec, and countless other gems.
*   Basecamp for Trix and inspiration behind Action Text.
*   The wider open-source community for their continuous innovation and collaboration.

---

## Contact

For any inquiries, feedback, or support regarding PrismBloom, please feel free to reach out:

*   **Email:** support@prismbloom.com
*   **GitHub Issues:** [https://github.com/your-username/PrismBloom-G24V5TD/issues](https://github.com/your-username/PrismBloom-G24V5TD/issues)
*   **Project Website (Planned):** [https://www.prismbloom.com](https://www.prismbloom.com)

Thank you for being a part of the PrismBloom journey. Let's cultivate amazing digital experiences together! 🚀
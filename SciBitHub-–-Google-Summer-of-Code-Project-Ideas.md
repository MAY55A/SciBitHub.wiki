## About SciBitHub

SciBitHub is an open-source platform for collaborative scientific research. It aims to connect researchers, students, and citizen scientists by providing a shared environment where they can create research projects, share resources and datasets, contribute to research tasks, explore results through visualizations, and communicate through discussions and forums.

The platform aims to make scientific research more accessible by allowing people to participate in research activities regardless of their academic or professional background.

SciBitHub is already a functional web application, with core features such as research project management, community contributions, discussions, data visualization, and user management implemented.

The proposed Google Summer of Code projects focus on improving existing features, fixing current problems, and introducing new capabilities to make the platform more reliable, scalable, and useful for scientific research.

Contributors can choose from the following project ideas depending on their interests and technical background.

## License

GNU Affero General Public License v3.0 (AGPL-3.0).

## Code of Conduct

Contributors are expected to follow the project's Code of Conduct and participate respectfully in the development community.

## Current State and Technology Stack

SciBitHub currently provides the following functionality:

- **Research project management:** Creating, managing, and discovering research projects.
- **Community contributions:** Participating in research tasks, submitting contributions, and contributing to scientific activities.
- **Discussions and forums:** Communicating with researchers and other contributors through discussions and project-related forums.
- **Data visualization:** Displaying research results through charts, tables, and image galleries.
- **Data management:** Uploading and downloading research-related files and datasets.
- **User management:** User profiles, role-based permissions, and administrative features.
- **Researcher verification:** Basic researcher background information and manual verification by administrators.
- **Notifications:** An existing notification system for keeping users informed about platform activity.

**Technology stack:**

- Frontend and application framework: Next.js 15, React 19, TypeScript.
- Styling: Tailwind CSS, ShadCN UI, Radix UI.
- Database and authentication: Supabase (PostgreSQL, Auth, Realtime).
- Object storage: MinIO and Supabase Storage.
- Data visualization: Recharts.
- Deployment: Vercel.

---

# Project Ideas

## 1. Improving Dataset Import and Storage

**Problem and motivation**

Currently, datasets are added to research tasks mainly through manual file uploads. This limits the flexibility of researchers who want to use datasets already available on external scientific platforms.

Additionally, the platform's storage options are limited, and data storage is currently disabled. Improving the storage infrastructure and providing more ways to import datasets would make SciBitHub more useful for research activities.

**Proposed tasks**

- Allow datasets to be imported using external links and APIs.
- Integrate scientific data repositories such as Zenodo and Figshare.
- Support additional scientific data formats.
- Improve the existing MinIO storage integration.
- Introduce a flexible storage architecture that supports different storage providers.
- Improve dataset uploading, downloading, organization, and management.

**Expected outcomes**

A more flexible dataset management system that allows researchers to import, store, and manage research datasets from different sources without relying exclusively on manual uploads.

**Useful skills:** TypeScript, Next.js, REST APIs, Supabase, object storage, MinIO, S3-compatible services.

## 2. Improving Data Visualization and AI-Assisted Analysis

**Problem and motivation**

SciBitHub already provides ways to visualize research results, including charts, tables, and image galleries. However, these features need further testing and improvements, particularly when handling larger datasets and more complex research results.

There is also an opportunity to explore AI-assisted tools that could help researchers understand and explore their data.

**Proposed tasks**

- Review, test, and improve existing charts and image galleries.
- Introduce additional chart types and visualization options.
- Improve filtering, sorting, and comparison of research results.
- Optimize visualization of large datasets.
- Explore AI-based tools that suggest suitable visualizations based on dataset characteristics.
- Implement AI-assisted summaries of research results.

**Expected outcomes**

A more reliable and interactive visualization system that helps researchers explore their results, identify patterns, and understand collected data more easily.

AI-assisted features should be treated as an exploratory extension, with appropriate attention to accuracy and the reliability of generated results.

**Useful skills:** TypeScript, React, Next.js, Recharts, data processing, Python, data visualization, basic machine learning or generative AI knowledge.

## 3. Research Results API and External Access

**Problem and motivation**

Research results are currently accessed mainly through the SciBitHub website. There are limited possibilities for external applications, scripts, and research tools to retrieve and reuse this information.

Providing a structured API would make SciBitHub data more accessible and encourage integration with other scientific tools and workflows.

**Proposed tasks**

- Design and implement an API for accessing research projects, datasets, and results.
- Allow external applications to retrieve research data.
- Implement appropriate authentication and access permissions.
- Support searching, filtering, and retrieving data through API endpoints.
- Provide clear API documentation and usage examples.
- Explore developing a Python library to simplify access to SciBitHub data.

**Expected outcomes**

A documented and secure API that allows researchers and developers to access and reuse SciBitHub data in their own applications, scripts, and research workflows.

An optional Python library could further simplify integration for researchers who primarily work with Python-based scientific tools.

**Useful skills:** TypeScript, Next.js, REST API design, Supabase, PostgreSQL, authentication, Python.

## 4. Improving Data Export

**Problem and motivation**

Data collected through research tasks can already be downloaded, but the existing export functionality needs improvements. Supporting additional formats and providing more control over exported information would make research results easier to reuse in external applications.

**Proposed tasks**

- Review and improve the existing data export implementation.
- Support additional export formats, including CSV, JSON, and Excel.
- Improve the handling of large data exports.
- Allow users to select specific fields or results for export.
- Include useful dataset information, such as column names and metadata.
- Improve compatibility with external research and data analysis tools.

**Expected outcomes**

A more flexible and reliable export system that allows researchers to retrieve their collected data in different formats and reuse it in their preferred scientific tools.

**Useful skills:** TypeScript, Next.js, PostgreSQL, data processing, CSV/JSON formats, Python.

## 5. Improving the Real-Time Notification System

**Problem and motivation**

SciBitHub already has a notification system, but real-time updates are not working reliably. Notifications are important for keeping users informed about activities related to their research projects and contributions.

Improving this system would make collaboration more effective and help users stay up to date.

**Proposed tasks**

- Investigate and fix existing real-time notification problems.
- Improve notification creation and delivery mechanisms.
- Introduce additional notification types for comments, contributions, and project updates.
- Improve read and unread notification management.
- Allow users to configure their notification preferences.
- Add automated tests to verify notification behavior.

**Expected outcomes**

A reliable real-time notification system that keeps users informed about relevant platform activity and improves communication between researchers and contributors.

**Useful skills:** TypeScript, React, Next.js, Supabase Realtime, PostgreSQL, asynchronous programming, testing.

## 6. Improving Researcher and Organization Verification

**Problem and motivation**

SciBitHub already has a basic researcher verification system. Researchers can provide information about their academic or professional backgrounds, and administrators can manually change their verification status.

However, the current process could be improved by introducing additional verification methods and a more structured review workflow.

Furthermore, extending verification to organizations and research institutions could improve trust and credibility across the platform.

**Proposed tasks**

- Introduce institutional email verification.
- Allow researchers to submit supporting documents, such as academic certificates or proof of affiliation.
- Improve the administrator review interface and workflow.
- Introduce different verification requirements depending on researcher categories.
- Maintain records of verification requests, decisions, and status changes.
- Explore integration with ORCID to help verify researcher identities and affiliations.
- Extend the verification process to organizations and research institutions.

**Expected outcomes**

A more comprehensive verification system that helps establish the credibility of researchers and organizations, increasing trust within the SciBitHub community.

**Useful skills:** TypeScript, Next.js, Supabase, authentication, database design, API integration, web security.

## 7. Improving Platform Security

**Problem and motivation**

As SciBitHub grows, protecting user accounts, uploaded files, and research data becomes increasingly important. The platform needs reliable security mechanisms to prevent unauthorized access, malicious uploads, and potential vulnerabilities.

This project focuses on reviewing existing security measures and strengthening the overall security of the application.

**Proposed tasks**

- Review and improve existing application security mechanisms.
- Strengthen validation of user inputs and uploaded files.
- Validate file types and sizes before accepting uploads.
- Review user permissions and access to private research data.
- Audit and improve Supabase Row Level Security (RLS) policies.
- Introduce automated security tests.
- Check application dependencies for known vulnerabilities.

**Expected outcomes**

A more secure platform with improved protection for user accounts, uploaded files, and research data.

**Useful skills:** TypeScript, Next.js, Supabase, PostgreSQL, RLS, authentication, web application security, automated testing.

## 8. Improving Website Performance and Scalability

**Problem and motivation**

As SciBitHub grows, an increasing number of users, research projects, datasets, and contributions may affect application performance.

Some parts of the platform may also require architectural improvements to support larger amounts of data and more simultaneous users.

This project focuses on identifying performance bottlenecks and improving the application to support future growth.

**Proposed tasks**

- Review the existing application architecture and identify performance issues.
- Improve page loading times and reduce unnecessary network requests.
- Optimize database queries and data retrieval.
- Improve the loading and rendering of large datasets and images.
- Reduce unnecessary processing on both the server and client.
- Introduce or improve caching mechanisms where appropriate.
- Evaluate application performance with larger datasets and more users.
- Identify architectural bottlenecks and propose improvements to support future scalability.

**Expected outcomes**

A faster and more reliable application capable of handling more users, larger datasets, and increased platform activity without significant performance degradation.

**Useful skills:** TypeScript, React, Next.js, PostgreSQL, database optimization, caching, performance profiling, web architecture.

---

## General Prerequisites

Applicants interested in contributing to SciBitHub should have:

- Basic to intermediate knowledge of JavaScript or TypeScript.
- Familiarity with React and modern web development.
- Basic understanding of databases and SQL.
- Familiarity with Git and GitHub.
- Ability to read and understand an existing codebase.
- Willingness to communicate, collaborate, and document their work.

Additional skills depend on the selected project idea and are listed in each proposal.

## Project Scope and Duration

Each project idea represents a potential direction for development rather than a fixed implementation plan. The final scope, milestones, and deliverables should be agreed upon with the mentors before development begins.

The selected project should be divided into clear milestones, including:

1. Understanding the existing implementation and identifying requirements.
2. Designing the proposed solution.
3. Implementing the selected improvements.
4. Testing and integrating the changes.
5. Preparing documentation and final deliverables.

The projects are intended to be suitable for the Google Summer of Code program, with their scope adjusted according to the selected contributor's experience and the program's duration.

## Getting Started

Contributors are encouraged to:

1. Explore the SciBitHub repository and understand its architecture.
2. Set up the project locally using the repository instructions.
3. Explore the existing implementation related to their preferred project idea.
4. Identify potential improvements and discuss them with the maintainers.
5. Submit an initial proposal describing the planned implementation, milestones, and expected outcomes.

**Project links:**

- GitHub repository: https://github.com/MAY55A/SciBitHub
- Live application: https://www.scibithub.tech/

We welcome contributors interested in open science, scientific collaboration, and building tools that make research more accessible.

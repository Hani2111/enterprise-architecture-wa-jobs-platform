# enterprise-architecture-wa-jobs-platform
A job seeker applying for a government role sees a few simple steps: choose job conditions, search, select a job, apply and submit details. Behind those steps sits a stack of services, data and infrastructure that has to work together. This project models that stack for a WA Government jobs platform, using a layered enterprise architecture view in ArchiMate-style notation.

The business layer shows the "Apply job" process and the information it uses: job conditions, seeker behaviour and future user details. The application layer shows the Job Application Portal and the services that support the process: job matching, authentication, application form handling, notification, user profile and analytics. The technology layer shows the database, file and web and application servers, web hosting, API integration, secure file storage, and the security and analytics engines that support them.

Each of the three data items is traced end to end, from business object to application data to the stored file that holds it, so a change in one layer can be followed through to the others.

This is a conceptual coursework model, not the architecture of any real WA Government system. Some mappings, such as which service supports which data and how servers are divided, are design assumptions and are flagged in the documentation.

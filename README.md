<p align="center"><a href="https://mateusqueiroz.vercel.app/pt" title="Open my portfolio"><picture><source media="(prefers-reduced-motion: reduce)" srcset="assets/rio-still.png"><img src="assets/rio-night.png" width="100%" alt="Mateus Queiroz — Software development in Rio de Janeiro, Brazil. Visit my portfolio."></picture></a></p>

<p align="center">I’m a Computer Science student looking for a software development internship.<br>I build REST APIs and web applications with C#, Java, Python and TypeScript.</p>

<p align="center"><a href="https://mateusqueiroz.vercel.app/pt" title="Open my portfolio"><img src="assets/portfolio.png" width="23%" alt="Portfolio"></a>&nbsp;&nbsp;<a href="https://www.linkedin.com/in/mateusqueirozandrade/" title="View my LinkedIn profile"><img src="assets/linkedin.png" width="23%" alt="LinkedIn"></a>&nbsp;&nbsp;<a href="mailto:mateusqandrade21@gmail.com" title="Email mateusqandrade21@gmail.com"><img src="assets/email.png" width="23%" alt="Email"></a></p>

<p align="center"><picture><source media="(max-width: 680px)" srcset="assets/selected-small.png"><img src="assets/selected.png" width="100%" alt="Selected projects"></picture></p>

<p align="center"><a href="https://github.com/MtsQueiroz/finance-tracker" title="View Finance Tracker on GitHub"><picture><source media="(max-width: 680px)" srcset="assets/finance-tracker-code-small.png"><img src="assets/finance-tracker-code.png" width="50%" alt="Finance Tracker | C# · ASP.NET Core · PostgreSQL. Track spending by category and compare it with your monthly budget. View source code."></picture></a><a href="https://finance-tracker-mtsqueiroz.onrender.com" title="Try the Finance Tracker demo"><picture><source media="(max-width: 680px)" srcset="assets/finance-tracker-demo-small.png"><img src="assets/finance-tracker-demo.png" width="50%" alt="Open the Finance Tracker live demo"></picture></a></p>

<p align="center"><a href="https://github.com/MtsQueiroz/supportdesk" title="View SupportDesk on GitHub"><picture><source media="(max-width: 680px)" srcset="assets/supportdesk-code-small.png"><img src="assets/supportdesk-code.png" width="50%" alt="SupportDesk | TypeScript · NestJS · Next.js. Assign tickets, set priorities and follow each conversation from start to finish. View source code."></picture></a><a href="https://supportdesk-vbfb.onrender.com" title="Try the SupportDesk demo"><picture><source media="(max-width: 680px)" srcset="assets/supportdesk-demo-small.png"><img src="assets/supportdesk-demo.png" width="50%" alt="Open the SupportDesk live demo"></picture></a></p>

<p align="center"><a href="https://github.com/MtsQueiroz/datapulse" title="View DataPulse on GitHub"><picture><source media="(max-width: 680px)" srcset="assets/datapulse-code-small.png"><img src="assets/datapulse-code.png" width="50%" alt="DataPulse | Python · FastAPI · Pandas. Compare World Bank indicators across countries and years. View source code."></picture></a><a href="https://datapulse-demo-60r5.onrender.com" title="Try the DataPulse demo"><picture><source media="(max-width: 680px)" srcset="assets/datapulse-demo-small.png"><img src="assets/datapulse-demo.png" width="50%" alt="Open the DataPulse live demo"></picture></a></p>

<p align="center"><sub>Live demos may take a minute to start on the first visit.</sub></p>

<details>
<summary>Backend design decisions</summary>

**[Finance Tracker](https://github.com/MtsQueiroz/finance-tracker)** — A composite foreign key checks the account, category and transaction type together. This prevents an expense from using an income category or a category owned by someone else.

**[SupportDesk](https://github.com/MtsQueiroz/supportdesk)** — A status change and its history entry share one database transaction. If either write fails, both roll back. The API returns HTTP 409 when Prisma reports a write conflict.

**[DataPulse](https://github.com/MtsQueiroz/datapulse)** — Each observation is identified by its source, country, indicator and year. Reimporting a revised value updates the existing row and keeps demo data separate from World Bank data.

</details>

<p align="center"><picture><source media="(max-width: 680px)" srcset="assets/technologies-small.png"><img src="assets/technologies.png" width="100%" alt="Technologies"></picture></p>

<p align="center"><picture><source media="(max-width: 680px)" srcset="assets/stack-0-small.png"><img src="assets/stack-0.png" width="50%" alt="Languages — C#, Java, Python, TypeScript"></picture><picture><source media="(max-width: 680px)" srcset="assets/stack-1-small.png"><img src="assets/stack-1.png" width="50%" alt="Backend — .NET, Spring Boot, NestJS, FastAPI"></picture></p>

<p align="center"><picture><source media="(max-width: 680px)" srcset="assets/stack-2-small.png"><img src="assets/stack-2.png" width="50%" alt="Frontend — React, Next.js, HTML, CSS"></picture><picture><source media="(max-width: 680px)" srcset="assets/stack-3-small.png"><img src="assets/stack-3.png" width="50%" alt="Data &amp; tools — PostgreSQL, Git, Docker, GitHub Actions"></picture></p>

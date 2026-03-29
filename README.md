<div align="center">
  <img src="public/professional_headshot.jpg" width="130" alt="Ronak Sankaranarayanan" />

  # Ronak Sankaranarayanan

  **Software Engineer** &nbsp;·&nbsp; McLean, VA &nbsp;·&nbsp; Passively Open to Opportunities

  [![Email](https://img.shields.io/badge/Email-ronaksankar216%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white)](mailto:ronaksankar216@gmail.com)
  [![Resume](https://img.shields.io/badge/Resume-Download-0A66C2?style=flat-square&logo=adobeacrobatreader&logoColor=white)](public/Ronak_Software_Engineer.pdf)
  [![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=flat-square&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ronaksankar/)
  [![Portfolio](https://img.shields.io/badge/Portfolio-Visit-111?style=flat-square&logo=vercel&logoColor=white)](https://ronakshankar.github.io/ronak-portfolio/)
  [![GitHub](https://img.shields.io/badge/GitHub-ronakshankar-181717?style=flat-square&logo=github&logoColor=white)](https://github.com/ronakshankar)
</div>

---

Software Engineer with **4+ years of experience** specializing in high-concurrency backend infrastructure and distributed system architecture. Expert in building resilient, thread-safe Java microservices and cloud-native data pipelines that achieve high-throughput transaction processing within AWS environments.

---

## Experience

<table>
  <tr>
    <td width="130" align="center">
      <img src="public/Capital-one-Logo-1.png" width="110" alt="Capital One" />
    </td>
    <td>
      <strong>Software Engineer</strong> &nbsp;·&nbsp; Capital One &nbsp;·&nbsp; <em>Jul 2022 – Present · McLean, VA</em><br/><br/>
      Primary engineer on the Orchestration Engine platform — building and maintaining distributed microservices on ECS Fargate that process customer data pipelines across S3 and DynamoDB.<br/><br/>
      <ul>
        <li>Reduced on-call triage time by <strong>55%</strong> by leading development of a workflow execution visualizer coordinated across 3 engineering teams</li>
        <li>Resolved a critical Sev-3 production outage by identifying an IAM misconfiguration and executing a roll-forward deployment, dropping the error rate from <strong>86% to 0.5%</strong></li>
        <li>Improved transaction throughput by <strong>25%</strong> by engineering thread-safe Java components using <code>AtomicReference</code> and <code>ConcurrentHashMap</code></li>
        <li>Scaled a fault-tolerant Lambda to <strong>120+ TPS</strong> via an SQS and DLQ-backed pipeline for DynamoDB CRUD operations with zero message loss across 10M+ test events</li>
        <li>Raised test coverage to <strong>90%+</strong> across 4 production microservices using JUnit 5 and Cucumber under TDD</li>
        <li>Eliminated manual remediation across 4 production components by building an agentic Claude Code pipeline to triage and generate reviewer-ready PRs</li>
        <li>Scaled workflow validation from 20 manual reviews to <strong>100+ automated checks/week</strong> via a Jenkins PR pipeline with GitHub API status checks</li>
      </ul>
      <code>Java</code> <code>Spring Boot</code> <code>AWS (ECS Fargate, Lambda, SQS, DLQ, S3, DynamoDB)</code> <code>React</code> <code>Jenkins</code> <code>Splunk</code>
    </td>
  </tr>
  <tr>
    <td width="130" align="center">
      <img src="public/WPI_logo.svg.png" width="90" alt="WPI" />
    </td>
    <td>
      <strong>Software Engineer (Research)</strong> &nbsp;·&nbsp; Worcester Polytechnic Institute &nbsp;·&nbsp; <em>May 2021 – May 2022 · Worcester, MA</em><br/><br/>
      Built and optimized data processing pipelines and automated training infrastructure on GPU-accelerated Linux environments to evaluate generative model performance at scale.<br/><br/>
      <ul>
        <li>Cut preprocessing latency by <strong>90%</strong> — from 3 hours to under 18 minutes — on a 1TB+ health sensor dataset by engineering a GPU-accelerated Feather-format pipeline</li>
        <li>Eliminated manual intervention across 40+ training experiments by automating end-to-end workflows, reducing per-experiment setup from 2 hours to under 5 minutes</li>
        <li>Improved classifier accuracy by <strong>15%</strong> over an imbalanced baseline by designing a synthetic data pipeline validated across 3 GAN architectures</li>
      </ul>
      <code>Python</code> <code>PyTorch</code> <code>Linux</code> <code>Shell Scripting</code> <code>YAML</code> <code>Feather</code>
    </td>
  </tr>
  <tr>
    <td width="130" align="center">
      <img src="public/market_simplified_logo.jpg" width="90" alt="Market Simplified" />
    </td>
    <td>
      <strong>Software Engineer</strong> &nbsp;·&nbsp; Market Simplified &nbsp;·&nbsp; <em>Jun 2019 – Jul 2020 · Chennai, India</em><br/><br/>
      Built a React Native stock trading app serving <strong>10,000+ daily active users</strong> across iOS and Android with real-time data streaming and secure transaction handling.<br/><br/>
      <ul>
        <li>Resolved a connection-flooding issue across 100+ watchlists by engineering a viewport-aware Pub/Sub system, cutting active WebSocket connections by <strong>70%</strong></li>
        <li>Slashed app cold-start time by <strong>60%</strong> and bundle size from 87MB to 35MB by migrating the JS runtime to Hermes</li>
        <li>Eliminated manual refresh requirements by <strong>90%</strong> by integrating 8+ REST APIs with secure token handling and typed JSON response parsing</li>
      </ul>
      <code>React Native</code> <code>Redux</code> <code>JavaScript</code> <code>WebSocket</code> <code>REST APIs</code> <code>Azure Pipelines</code>
    </td>
  </tr>
</table>

---

## Key Projects

**Workflow Execution Visualizer** &nbsp;·&nbsp; *Capital One*
> Replaced manual Splunk log decoding with a React Flow visualizer rendering full workflow execution traces on demand — reducing per-incident triage time from ~22 minutes to under 10 minutes.
> `Java` `Spring Boot` `Spring AOP` `React.js` `React Flow` `AWS (DynamoDB, S3)`

**Workflow Config Polling Service** &nbsp;·&nbsp; *Capital One*
> Eliminated orchestrator redeployments by implementing a multi-threaded S3 polling service that incrementally syncs 300+ workflow configs into an in-memory cache every 5 minutes, with fault-tolerant fallback and PagerDuty alerting.
> `Java` `Spring Boot` `ECS Fargate` `AWS S3` `Multi-threading` `In-memory Caching` `Splunk`

**WireTunnel** &nbsp;·&nbsp; *Personal Project*
> WebSocket-to-TCP protocol proxy in Go using Goroutine pairs per connection, sustaining 2.5GB/hr throughput across 10,000+ simultaneous connections. Includes a non-blocking observability pipeline that saves 4GB of disk storage daily with zero measurable latency impact.
> `Go` `Goroutines` `Worker Pools` `WebSocket` `TCP`

---

## Education

<table>
  <tr>
    <td width="130" align="center">
      <img src="public/WPI_logo.svg.png" width="90" alt="WPI" />
    </td>
    <td>
      <strong>Worcester Polytechnic Institute</strong><br/>
      M.S. Computer Science &nbsp;·&nbsp; Aug 2020 – May 2022
    </td>
  </tr>
  <tr>
    <td width="130" align="center">
      <img src="public/Anna_university_logo.jpeg" width="90" alt="WPI" />
    </td>
    <td>
      <strong>Anna University</strong><br/>
      B.E. Information Technology &nbsp;·&nbsp; Aug 2015 – May 2019
    </td>
  </tr>
</table>

---

## Technical Skills

| Category | Technologies |
|---|---|
| **Languages & Frameworks** | Java, Spring Boot, Hibernate, JPA, Python, Go, JavaScript, React.js, React Native, Redux, REST APIs, GraphQL, Shell Scripting |
| **Cloud & Infrastructure** | AWS (ECS Fargate, Lambda, SQS, DLQ, S3, DynamoDB, CloudWatch, IAM, Route 53), Docker, GitHub Actions, Azure Pipelines |
| **Databases & Storage** | DynamoDB, SQL, NoSQL, Snowflake, Amazon S3 |
| **Observability & Testing** | Splunk, PagerDuty, CloudWatch, Jenkins CI/CD, Cucumber, JUnit 5 |
| **Developer Tools** | Jira, GitHub, Claude Code, Linux, Maven |

---

<div align="center">
  <sub>Open to backend, platform, and infrastructure engineering roles · <a href="mailto:ronaksankar216@gmail.com">ronaksankar216@gmail.com</a></sub>
</div>

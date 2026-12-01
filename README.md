<p><a href="https://github.com/Rishikesh10925"><img src="assets/banner.png" width="100%" alt="Rishikesh Talpalikar. Software Developer, AI/ML, Data Science, Full Stack. I build machine-learning systems that know when not to be trusted, and the full-stack software that puts them in front of real users."></a></p>

<p align="center">
  <a href="https://github.com/Rishikesh10925"><img src="assets/btn-github.png" height="46" alt="GitHub"></a>&nbsp;
  <a href="mailto:rishikeshtalpalikar@gmail.com"><img src="assets/btn-email.png" height="46" alt="Email"></a>&nbsp;
  <a href="https://www.linkedin.com/in/t-rishikesh"><img src="assets/btn-linkedin.png" height="46" alt="LinkedIn"></a>&nbsp;
  <a href="https://rishikesh-33868.web.app/"><img src="assets/btn-web.png" height="46" alt="Website"></a>
</p>

<br>

<p><img src="assets/sec-about.png" width="100%" alt="01 — About"></p>

I'm a final-year B.Tech CSE (Data Science) student at **NMIMS STME Hyderabad**.

Most of what I build sits where a model meets real people: a support desk, a city road crew, a building inspector, a diagnostic centre's front desk. That has made me care less about the headline accuracy and more about the questions that come after it. What happens on inputs the model has never seen? How often is it wrong when it sounds sure? Who catches it when it is?

So my projects tend to ship with frozen test sets, hypotheses written down before the results, and a section called *Limitations*. I would rather show you a result that didn't work, and why, than a number I can't reproduce.

Away from the models I'm a full-stack developer: FastAPI and Flask backends, React frontends, PostgreSQL, PHP and MySQL for operations software, and AWS when it has to run somewhere real.

<br>

<p><img src="assets/sec-stack.png" width="100%" alt="02 — Toolkit"></p>

<p><img src="assets/stack.png" width="100%" alt="Languages: Python, TypeScript, JavaScript, Java, PHP, SQL. Frontend: React, Vite, Tailwind CSS, Leaflet, Chart.js, Streamlit, Android. Backend: FastAPI, Flask, SQLAlchemy, Node.js, REST and JWT. AI/ML: PyTorch, TensorFlow, scikit-learn, Ultralytics YOLO, Hugging Face, OpenCV, LangGraph, Ollama, PySpark. Databases: PostgreSQL with pgvector and PostGIS, MySQL, SQLite, DynamoDB. Cloud/DevOps: AWS (EC2, RDS, S3, Lambda, Cognito), Terraform, Docker, GitHub Actions, Nginx. Tools: Git, DVC, pytest, Linux, Android Studio."></p>

<br>

<p><img src="assets/sec-work.png" width="100%" alt="03 — Selected work"></p>

<p><a href="https://github.com/Rishikesh10925/Ticket_Sense"><img src="assets/card-ticketsense.png" width="100%" alt="TicketSense: drafts cited answers to support tickets with a local LLM, then decides with a calibrated gate whether an engineer should see the draft. Routing macro-F1 0.911; 0 of 40 prompt-injection attacks reached an engineer; 6.4 s median per ticket."></a></p>

> **Why it's interesting.** Most LLM demos stop at a fluent answer. TicketSense checks every claim against its evidence, blocks commands and URLs the evidence doesn't contain, and treats *"don't show this draft"* as a valid output. The test set was sealed and read once, and the write-up says plainly where the confidence model did not beat its best single signal. Built with Aashritha Reddy and Shivaganesh.<br>
> [Repository](https://github.com/Rishikesh10925/Ticket_Sense) · [Locked-test results](https://github.com/Rishikesh10925/Ticket_Sense/blob/main/docs/results/locked-final-judge.md)

<br>

<p><img src="assets/card-diagnostic.png" width="100%" alt="Diagnostic Centre: manager dashboard of a management system for an imaging centre, with patient, bill and revenue totals and test-category charts. Real application running on fictional demo data."></p>

> **Why it's interesting.** It models how a centre actually runs, not a CRUD demo. Receptionists bill, report writers fill Word templates, accountants settle referral-doctor payouts, managers approve bill edits, and a super-admin compares doctor-level performance. Five roles, one database, generated PDF bills.<br>
> The repository is private. These screenshots run the real code on fictional demo records.

<br>

<p><a href="https://github.com/Rishikesh10925/PRISM"><img src="assets/card-prism.png" width="100%" alt="PRISM: pothole segmentation, severity scoring and repair prioritisation. Test mask mAP@0.5 0.685; 5 merged data sources; 203 automated tests. The image shows the model's hardest test image, where it found 25 of 55 potholes."></a></p>

> **Why it's interesting.** Detection is the easy part. PRISM turns each mask into an interpretable severity score from area, relative depth and edge irregularity. It then ranks repairs by road type and recurrence, with weights a city engineer can adjust live on the map. The image above is deliberately its *worst* test case.<br>
> [Repository](https://github.com/Rishikesh10925/PRISM) · [Reliability report](https://github.com/Rishikesh10925/PRISM/blob/main/docs/phase9/01_reliability_improvement_report.md)

<br>

<p><a href="https://github.com/Rishikesh10925/Certus"><img src="assets/card-certus.png" width="100%" alt="Certus: a conformal risk-control layer over frozen vision-language models for building-defect triage. The miss-rate guarantee holds on the calibration site, breaks to 2.0–3.2 times epsilon on a new site, and localized conformal correction restores it to 0.70 times epsilon."></a></p>

> **Why it's interesting.** Conformal risk control promises a bound on missed defects, as long as the deployment site looks like the calibration site. Certus measures what happens when it doesn't: the bound breaks two to three times over. It then compares three corrections on how much of the guarantee they recover and how much extra human review they cost.<br>
> [Repository](https://github.com/Rishikesh10925/Certus) · [All figures](https://github.com/Rishikesh10925/Certus/tree/main/figures)

<br>

<p><a href="https://github.com/Rishikesh10925/Result_management"><img src="assets/card-resultcloud.png" width="100%" alt="ResultCloud: student result management on AWS (EC2, RDS, S3, IAM, CloudWatch) with student, faculty and admin portals, provisioned by Terraform. Screenshot shows the real student dashboard with a seeded demo student."></a></p>

> **Why it's interesting.** A cloud course project taken through to infrastructure as code. One Terraform command creates the AWS resources, Gunicorn and Nginx serve it, and CloudWatch watches it. The GPA engine is tested output for output against the reference implementation it replaced.<br>
> [Repository](https://github.com/Rishikesh10925/Result_management) · [AWS deployment guide](https://github.com/Rishikesh10925/Result_management/blob/main/docs/AWS_DEPLOYMENT.md)

<br>

<p><a href="https://github.com/Rishikesh10925/Sentiment_Analysis"><img src="assets/card-signal.png" width="100%" alt="Signal: sentiment analytics over 1.65 million real X/Twitter and Reddit posts, scored in 82 seconds, with SHAP explanations. Aspect-based macro-F1 0.611; removing the top-3 explanation tokens drops the predicted probability by 0.388."></a></p>

> **Why it's interesting.** The dashboard shows model predictions and keeps gold labels out of the product, and every number in the README comes from a committed script. The research notes include the results that went against the textbook.<br>
> [Repository](https://github.com/Rishikesh10925/Sentiment_Analysis) · [Research notes](https://github.com/Rishikesh10925/Sentiment_Analysis/blob/main/docs/RESEARCH.md)

<br>

<p><img src="assets/sec-more.png" width="100%" alt="04 — Also built"></p>

<p>
<a href="https://github.com/Rishikesh10925/hackathon-platform"><img src="assets/idx-hackathon.png" width="100%" alt="Hackathon Platform: serverless judging platform with event-scoped judge queues and live leaderboards. React, Cognito, Lambda, API Gateway, DynamoDB."></a><br>
<a href="https://github.com/Rishikesh10925/Real-vs-Fake-image-detector"><img src="assets/idx-fakeface.png" width="100%" alt="Real vs. Fake Faces: MobileNetV2 transfer learning with Grad-CAM. TensorFlow, OpenCV, Streamlit."></a><br>
<a href="https://github.com/Rishikesh10925/Adsa_password"><img src="assets/idx-password.png" width="100%" alt="Password Auditor: client-side batch password auditing. React, Vite."></a><br>
<a href="https://github.com/Rishikesh10925/Dijkstra-and-Link-State-Routing-Visualizer"><img src="assets/idx-dijkstra.png" width="100%" alt="Routing Visualizer: step-through Dijkstra building a link-state routing table. Python, Pygame."></a><br>
<a href="https://github.com/Rishikesh10925/Xpot"><img src="assets/idx-xpot.png" width="100%" alt="Xpot: Android parking marketplace. Java, Android, SQLite."></a><br>
<a href="https://github.com/Rishikesh10925/Dbms_Project"><img src="assets/idx-rema.png" width="100%" alt="REMA: real-estate listings and transactions. PHP, MySQL, Docker."></a>
</p>

<br>

<p><img src="assets/sec-now.png" width="100%" alt="05 — Right now"></p>

<p><img src="assets/now.png" width="100%" alt="Publishing: Certus — the paper is drafted and the arXiv preprint is next, waiting on reviewer feedback. Designing next: a TicketSense browser extension that answers from the knowledge base or files the complaint for you — planned, not built yet. Still open: PRISM field testing on real roads and calibrating severity weights with more human ratings."></p>

<br>

<p><img src="assets/sec-contact.png" width="100%" alt="06 — Contact"></p>

<p><a href="mailto:rishikeshtalpalikar@gmail.com"><img src="assets/footer.png" width="100%" alt="Let's build something that holds up. rishikeshtalpalikar@gmail.com"></a></p>

<p align="center">
  <a href="https://github.com/Rishikesh10925">github.com/Rishikesh10925</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="mailto:rishikeshtalpalikar@gmail.com">rishikeshtalpalikar@gmail.com</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://www.linkedin.com/in/t-rishikesh">LinkedIn</a>&nbsp;&nbsp;·&nbsp;&nbsp;<a href="https://rishikesh-33868.web.app/">Website</a>
</p>

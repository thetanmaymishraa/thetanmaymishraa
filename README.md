\documentclass[a4paper,10pt]{article}
\usepackage[empty]{fullpage}
\usepackage{titlesec}
\usepackage[usenames,dvipsnames]{color}
\usepackage{enumitem}
\usepackage[hidelinks]{hyperref}
\usepackage{fancyhdr}
\usepackage[english]{babel}
\usepackage{fontawesome5}

\pagestyle{fancy}
\fancyhf{}
\fancyfoot{}
\renewcommand{\headrulewidth}{0pt}
\renewcommand{\footrulewidth}{0pt}

% Balanced margins
\addtolength{\oddsidemargin}{-0.5in}
\addtolength{\evensidemargin}{-0.5in}
\addtolength{\textwidth}{1.0in}
\addtolength{\topmargin}{-0.45in}
\addtolength{\textheight}{0.9in}

\urlstyle{rm}
\raggedbottom
\raggedright

% Clean section rule
\titleformat{\section}{
  \vspace{8pt}\scshape\raggedright\large\bfseries
}{}{0em}{}[\color{black}\titlerule \vspace{4pt}]

% Custom commands
\newcommand{\entryHeader}[4]{%
  \vspace{4pt}\noindent
  \begin{minipage}[t]{0.74\textwidth}
    \textbf{#1} \textit{#2}
  \end{minipage}%
  \begin{minipage}[t]{0.26\textwidth}
    \raggedleft \small \textit{#3} \\ #4
  \end{minipage}\par\vspace{1pt}
}

\newcommand{\detailBullet}[2]{%
  \item \textbf{#1:} #2
}

\setlist[itemize]{leftmargin=14pt, itemsep=1.5pt, topsep=1pt, parsep=0pt}
\pdfgentounicode=1

\begin{document}

%---------- HEADER ----------
\begin{center}
    {\LARGE \scshape Tanmay Mishra} \\[2pt]
    {\small \textbf{B.Tech (2026), VIT Vellore} \,|\, Business Analytics, Product \& Operations} \\[2pt]
    {\small
      \raisebox{-0.1\height}\faPhone\ +91-9424689239 \quad
      \href{mailto:thetanmaymishraa@gmail.com}{\raisebox{-0.1\height}\faEnvelope\ \underline{thetanmaymishraa@gmail.com}} \quad
      \href{https://www.linkedin.com/in/thetanmaymishra}{\raisebox{-0.1\height}\faLinkedin\ \underline{linkedin.com/in/thetanmaymishra}}
    }
\end{center}

%---------- EDUCATION ----------
\section{Education}
\entryHeader{Vellore Institute Of Technology}{B.Tech in Electronics and Communication (CGPA: 8.32)}{Vellore, India}{Sept 2022 -- July 2026}
\entryHeader{Shri Ganesh Higher Secondary School}{High School in Mathematics \,|\, Class 10th: 91.6\% \,|\, Class 12th: 92.8\%}{Sidhi, India}{Sept 2008 -- Jul 2021}

%---------- EXPERIENCE ----------
\section{Experience}
\entryHeader{CropSky}{--- Team Lead}{Vellore, India}{Aug 2024 -- Feb 2026}
\begin{itemize}
  \detailBullet{AI AgriTech}{Led AI-powered drone development and satellite vegetation analysis using QGIS, ArcGIS, and Landsat imagery.}
\end{itemize}

\entryHeader{VIT Technology Business Incubator (VIT-TBI)}{--- Pre-Incubatee}{Vellore, India}{Aug 2024 -- Feb 2026}
\begin{itemize}
  \detailBullet{Venture Development}{Secured INR 2 Lakhs prototype funding and selected for the VIT-TBI--UofT India Foundation SVAP cohort.}
\end{itemize}

\entryHeader{Finlatics}{--- Business Analyst Intern}{Online}{Jul 2023 -- Aug 2023}
\begin{itemize}
  \detailBullet{Business Analytics}{Performed financial analysis and developed Power BI dashboards for data-driven decision-making.}
\end{itemize}

\entryHeader{Indian Institute of Technology, Guwahati}{--- Research Intern}{Guwahati, India}{May 2025 -- Jul 2025}
\begin{itemize}
  \detailBullet{IoT Systems}{Developed secure IoT communication using TI CC1350, IEEE 802.15.4 TSCH, and LoRa.}
\end{itemize}

%---------- SKILLS SUMMARY ----------
\section{Skills Summary}
\begin{itemize}
  \detailBullet{Management \& Strategy}{Project Management, Agile \& Scrum, Cross-Functional Collaboration, Stakeholder Communication, Team Leadership, Problem Solving, Sprint Planning, Process Optimization, Risk Mitigation, Requirement Gathering, KPI \& OKR Tracking, Technical Documentation}
  \detailBullet{Data Analytics \& BI}{Advanced Excel, SQL, Tableau, Power BI, Data Visualization, Statistical Analysis, Data-Driven Decision Making, Jira}
  \detailBullet{Programming \& Databases}{Python, R, MATLAB, DBMS}
  \detailBullet{AI \& Computer Vision}{Machine Learning, Computer Vision (OpenCV)}
\end{itemize}

%---------- PROJECTS ----------
\section{Projects}
\entryHeader{Stockyy Stock Price Prediction}{--- Big Data Analytics \& Forecasting}{\href{https://github.com/thetanmaymishraa}{\faLink\ GitHub}}{}
\begin{itemize}
  \detailBullet{Pipeline}{Built a big data pipeline using Apache Spark and PySpark to process market records and train predictive ML models in Python.}
\end{itemize}

\entryHeader{AI Smart Traffic Control System}{--- Computer Vision \& Edge AI}{\href{https://www.linkedin.com/in/thetanmaymishra/details/certifications/}{\faLink\ VDAT 2024}}{}
\begin{itemize}
  \detailBullet{Deployment}{Presented at VDAT 2024; engineered real-time vehicle detection via OpenCV on a Microchip SAMA5D27 edge platform to optimize traffic timings.}
\end{itemize}

\entryHeader{Error Sound Alert Extension}{--- Developer Tooling \& TypeScript}{\href{https://github.com/thetanmaymishraa/error-sound-alert}{\faLink\ Market}}{}
\begin{itemize}
  \detailBullet{Tooling}{Created a VS Code extension utilizing the Diagnostics API and a custom webview sound engine to play audio alerts on compilation errors.}
\end{itemize}

\entryHeader{Fractal-Based Antenna Systems}{--- RF Design \& Hardware Prototyping}{Academic Research}{}
\begin{itemize}
  \detailBullet{Design \& Fab}{Simulated and printed two fractal antennas (one circularly polarized, one linearly polarized) to optimize bandwidth and radiation traits.}
\end{itemize}

\entryHeader{STM32 Embedded Development Board}{--- Custom Hardware Design \& Layout}{Personal Project}{}
\begin{itemize}
  \detailBullet{System}{Designed a custom board (STM32 Cortex-M4, 168 MHz, 1MB Flash) using KiCad with hardware support for UART, SPI, I2C, CAN, and SWD/JTAG.}
\end{itemize}

\entryHeader{UAV-Compatible LiDAR Payload}{--- Robotics, SLAM \& Sensor Fusion}{\href{https://github.com/thetanmaymishraa/bot_ws}{\faLink\ Codebase}}{}
\begin{itemize}
  \detailBullet{Robotics}{Developed an autonomous inspection framework using ROS2, incorporating 2D/3D LiDAR, SLAM, and Edge AI-based anomaly detection.}
\end{itemize}

\entryHeader{ML-Based Network Intrusion Detection}{--- Embedded Machine Learning}{\href{https://github.com/thetanmaymishraa/NIDS}{\faLink\ Codebase}}{}
\begin{itemize}
  \detailBullet{Firmware}{Deployed lightweight packet classification ML models onto resource-constrained ESP32 microcontrollers using C++ and Arduino.}
\end{itemize}

%---------- TECHNICAL PUBLICATIONS ----------
\section{Technical Publications}
\entryHeader{Wavelength Optimisation Framework for Underwater Optical Wireless}{--- First Author}{\href{https://www.sciencedirect.com/science/article/pii/S2666950126001926}{\faLink\ Results in Optics}}{April 2026}
\begin{itemize}
  \detailBullet{Publication}{Led the end-to-end modeling and multi-parameter optimization of a geometry-based non-line-of-sight (NLOS) optical link across three Jerlov water classes, evaluating electro-optical performance trade-offs to determine optimal operating wavelengths.}
\end{itemize}

\entryHeader{Circularly Polarized Fractal Antenna for RFID}{--- Presented at the conference}{\href{https://ieee.org}{\faLink\ IEEE MPCON 2026}}{2026}
\begin{itemize}
  \detailBullet{Publication}{Designed a fractal-inspired circularly polarized antenna tailored for RFID reader systems, optimizing impedance bandwidth and axial ratio parameters.}
\end{itemize}

\entryHeader{Graphene-Inspired THz Reconfigurable Antennas}{--- Co-Author}{\href{https://ieee.org}{\faLink\ IEEE Xplore}}{2025}
\begin{itemize}
  \detailBullet{Publication}{Proposed a compact, graphene-based THz reconfigurable antenna with 2--4 THz tunability for biomedical applications using SRRs and electrostatic biasing.}
\end{itemize}

\entryHeader{Monostatic Radar System for Target Detection}{--- Co-Author}{\href{https://ieee.org}{\faLink\ IEEE Xplore}}{2024}
\begin{itemize}
  \detailBullet{Publication}{Developed MATLAB simulations for radar signal processing, achieving a target detection accuracy of 99\% across a 5km operational range.}
\end{itemize}

%---------- POLICY & SOCIAL SCIENCE PRESENTATIONS ----------
\section{Policy \& Social Science Presentations}
\entryHeader{Global Research Consortium \& Institute for Humanities}{--- Presenter (Best Presenter Award) \href{https://drive.google.com/file/d/1xHCOY7MTG3kZANrIx-BE3inZUexU5yAB/view?usp=sharing}{\faLink\ Certificate}}{New Delhi, India}{May 2026}
\begin{itemize}
  \detailBullet{Abstract}{Authored and presented the abstract titled ``Who speaks for India? Democracy, Digital Public and the representation in politics in twenty first century,'' securing the Best Presenter Award.}
\end{itemize}

%---------- PATENTS ----------
\section{Patents}
\entryHeader{Wavelength Optimization for NLOS Underwater Wireless Optical Communication}{--- Indian Patent Application No: 202641068181 (Published)}{\href{https://drive.google.com/file/d/1o-PM1KcM4xEbnY0jm8-bXD9p4wxkyOzu/view?usp=sharing}{\faLink\ Patent Link}}{June 2026}
\begin{itemize}
  \detailBullet{Patent}{Co-invented a method for optimizing wavelengths in non-line-of-sight underwater wireless optical communication using scattering models and SNR evaluations.}
\end{itemize}

\entryHeader{Modular Autonomous System for Real-Time Underground Hazard Detection}{--- Indian Patent Application No: 202641063141 (Published)}{\href{https://drive.google.com/file/d/1yyk3Tf0aFw-x2sVZqjOC-UOadFAjPnIM/view?usp=sharing}{\faLink\ Patent Link}}{May 2026}
\begin{itemize}
  \detailBullet{Patent}{Co-invented a modular autonomous platform using sensor fusion, LiDAR mapping, and remote telemetry for continuous underground environment safety monitoring.}
\end{itemize}

\entryHeader{Fractal-Based Octagonal Antenna}{--- Design Patent Secured}{\href{https://drive.google.com/file/u/1/d/1c-FRcMw_YieN-iLBFc9oz4Cz8ILiJQqF/view?usp=drivesdk}{\faLink\ Design Patent}}{June 2024}
\begin{itemize}
  \detailBullet{Patent}{Secured a design patent for an innovative geometric Fractal-Based Octagonal Antenna architecture.}
\end{itemize}

%---------- HONORS AND AWARDS ----------
\section{Honors and Awards}
\begin{itemize}
  \item Raman Research Award (September 2026), Office of Academic Research, VIT Vellore, for first-author Scopus-indexed publication on ``Wavelength optimisation framework for non-line-of-sight underwater optical wireless communication.''
  \item Best Presenter Award, Global Research Consortium \& Institute of Humanities (New Delhi) for the paper ``Who speaks for India? Democracy, Digital divide and Representation in politics at twenty first century.''
  \item 2nd Prize, Reboot Hackathon (IEEE-RAS, VIT Vellore) among 30 teams.
  \item 2nd Prize, Roboverse Hackathon (IEEE-RAS, VIT Vellore) for successfully developing the prototype.
  \item Top 16 Finalist, National Startup Competition (Central University of Rajasthan).
  \item 1st Prize Winner, Agrithon (VIT Vellore) for excellence in agricultural innovation.
  \item Selected for IDE Bootcamp 2024 (NIT Karnataka) with CropSky.
\end{itemize}

%---------- CERTIFICATIONS ----------
\section{Certifications}
\begin{itemize}
  \item \href{https://credentials.databricks.com/84096ff3-a407-44fa-b215-c932fa86f0f5}{Microsoft Certified: Azure AI Fundamentals / Databricks Academy Accreditation -- Generative AI Fundamentals} (Apr 2025 -- Apr 2027)
  \item \href{https://www.credly.com/badges/26a5e738-e26a-44de-8645-501640545b3b/public_url}{Microsoft Certified: Azure AI Fundamentals} (July 2024)
  \item \href{https://www.iirs.gov.in/EDUSAT-News}{AI/ML Geodata Analysis (ISRO)} (August 2024)
  \item \href{https://drive.google.com/file/d/1GefvSL0EODM4gDsMS9oMEGm97V6X1nim/view?usp=sharing}{Ansible Essentials for Network Engineers (Nvidia)} (February 2025)
  \item \href{https://www.credly.com/badges/b4215420-0f7a-44a3-b4d7-d05314d1c26c/linked_in_profile}{Custom Compiler: Schematic Entry Exam (Synopsys)} (February 2025)
  \item \href{https://www.credly.com/badges/4e8325c7-36d5-4583-a744-35d979a3273a/linked_in_profile}{SystemVerilog For RTL Design Exam (Synopsys)}
  \item \href{https://drive.google.com/drive/u/2/folders/1Gs9xqVP2k1i5wGvJOKlHsqXRTkLTU4_4}{Oracle Cloud Infrastructure 2025 Foundations Associate}
  \item \href{https://drive.google.com/drive/u/2/folders/1Gs9xqVP2k1i5wGvJOKlHsqXRTkLTU4_4}{Oracle Cloud Infrastructure 2025 AI Foundations Associate}
\end{itemize}

\end{document}

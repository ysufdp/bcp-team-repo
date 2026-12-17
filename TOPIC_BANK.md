\documentclass[a4paper,11pt]{article}

% ---------------------------------------------------------------- A4 page layout
% 210 mm x 297 mm, 25 mm side margins, 20 mm top margin
\setlength{\paperwidth}{210mm}
\setlength{\paperheight}{297mm}
\ifdefined\pdfpagewidth \pdfpagewidth=\paperwidth \pdfpageheight=\paperheight \fi
\ifdefined\pagewidth \pagewidth=\paperwidth \pageheight=\paperheight \fi
\setlength{\hoffset}{0pt}
\setlength{\voffset}{0pt}
\setlength{\textwidth}{160mm}
\setlength{\oddsidemargin}{\dimexpr 25mm - 1in\relax}
\setlength{\evensidemargin}{\oddsidemargin}
\setlength{\topmargin}{\dimexpr 20mm - 1in\relax}
\setlength{\headheight}{0pt}
\setlength{\headsep}{0pt}
\setlength{\textheight}{245mm}
\setlength{\footskip}{12mm}

% ---------------------------------------------------------------- font
% LaTeX's standard font, Computer Modern. For a sans-serif look instead,
% remove the % at the start of the next line.
% \renewcommand{\familydefault}{\sfdefault}

\setlength{\parindent}{0pt}
\setlength{\parskip}{4pt}
\setlength{\fboxsep}{6pt}
\setlength{\fboxrule}{0.5pt}
\renewcommand{\arraystretch}{1.35}

% ---------------------------------------------------------------- helpers
% Check boxes: \yes is ticked, \no is empty
\newcommand{\tickbox}[1]{{\setlength{\unitlength}{1pt}\raisebox{-0.5pt}{\begin{picture}(8,8)\put(0,0){\framebox(8,8){}}#1\end{picture}}}}
\newcommand{\no}{\tickbox{}}
\newcommand{\yes}{\tickbox{\put(0,0.3){\makebox(8,8){\footnotesize$\times$}}}}
% Small heading inside boxes and tables
\newcommand{\caps}[1]{\textbf{\footnotesize\MakeUppercase{#1}}}
% A full-width box
\newcommand{\fullbox}[1]{\noindent\fbox{\parbox{\dimexpr\linewidth-2\fboxsep-2\fboxrule\relax}{%
  \setlength{\parskip}{3pt}#1}}}
% One answer field: a label and a framed box
\newcommand{\field}[2]{\par\vspace{5pt}\fullbox{\caps{#1}\par\vspace{1pt}#2}\par}
% A line to write or sign on
\newcommand{\writeline}[1]{\rule[-0.4ex]{#1}{0.4pt}}

% ---------------------------------------------------------------- topic environment
% \begin{topic}{rank}{working title}{source lab}{paradigm}{interest 1-5}{feasibility 1-5}
\makeatletter
\newenvironment{topic}[6]{%
  \expandafter\gdef\csname tb@title@#1\endcsname{#2}%
  \expandafter\gdef\csname tb@lab@#1\endcsname{#3}%
  \expandafter\gdef\csname tb@int@#1\endcsname{#5}%
  \expandafter\gdef\csname tb@fea@#1\endcsname{#6}%
  \clearpage
  \noindent\rule{\linewidth}{1.2pt}\par\vspace{2pt}
  \noindent\caps{Topic #1 \textbar\ #3 \textbar\ #4}\hfill\fbox{\textbf{Rank #1}}\par\vspace{4pt}
  {\Large\bfseries #2\par}\vspace{6pt}
  Team interest: \textbf{#5}/5\quad\textbar\quad Feasibility: \textbf{#6}/5\par\vspace{2pt}
  \noindent\rule{\linewidth}{0.4pt}\par
}{\par}
\newcommand{\topicfield}[2]{\csname tb@#1@#2\endcsname}

% ---------------------------------------------------------------- footer with "Page X of Y"
\def\ps@topicbank{%
  \let\@oddhead\@empty \let\@evenhead\@empty
  \def\@oddfoot{\footnotesize CCSFEN1L Software Engineering \textbar\ Topic Bank Submission
    \textbar\ \TeamName\hfil Page \thepage\ of \pageref{tb@lastpage}}%
  \let\@evenfoot\@oddfoot}
\AtEndDocument{\label{tb@lastpage}}
\makeatother
\pagestyle{topicbank}

% =============================================================================
%  PART A | TEAM DETAILS
% =============================================================================
\newcommand{\TeamName}{TeamBCP}
\newcommand{\Section}{BSCS241A}
\newcommand{\Repository}{https://github.com/ysufdp/bcp-team-repo}
\newcommand{\DateSubmitted}{December 18, 2026}
\newcommand{\Adviser}{Unassigned (To be confirmed)}
% Members: full name and role
\newcommand{\MemberOne}{Portus, Yussuf D.}              \newcommand{\RoleOne}{Project Lead / Repository Admin}
\newcommand{\MemberTwo}{Breis, Jasper Miguel A.}        \newcommand{\RoleTwo}{Technical Lead / Developer}
\newcommand{\MemberThree}{Cada, Jann Rafa Domingo B.}   \newcommand{\RoleThree}{Documentation and QA Lead}
\newcommand{\MemberFour}{}                              \newcommand{\RoleFour}{}

\begin{document}
\thispagestyle{topicbank}

% ---------------------------------------------------------------- title block
\noindent\rule{\linewidth}{1.2pt}\par\vspace{4pt}
\caps{CCSFEN1L Software Engineering \textbar\ 2nd Term, A.Y. 2026-2027}\par\vspace{6pt}
{\LARGE\bfseries Topic Bank Submission\par}\vspace{4pt}
{\large Three thesis ideas, ranked\par}\vspace{6pt}
\noindent\rule{\linewidth}{0.4pt}\par\vspace{8pt}

% ---------------------------------------------------------------- team details
\noindent\begin{tabular}{@{}p{33mm}p{122mm}@{}}
  \textbf{Team name}      & \TeamName \\
  \textbf{Section}        & \Section \\
  \textbf{Repository}     & \texttt{\Repository} \\
  \textbf{Adviser}        & \Adviser \\
  \textbf{Date submitted} & \DateSubmitted \\
\end{tabular}

\vspace{8pt}
\noindent\begin{tabular}{@{}p{93mm}p{62mm}@{}}
  \hline
  \caps{Member} & \caps{Role} \\ \hline
  \MemberOne   & \RoleOne \\
  \MemberTwo   & \RoleTwo \\
  \MemberThree & \RoleThree \\ \hline
\end{tabular}

\vspace{12pt}
\fullbox{\caps{Instructions}\par\small
  \begin{enumerate}
    \setlength{\itemsep}{1pt}\setlength{\parskip}{0pt}
    \item Choose your team's \textbf{three strongest ideas} from \texttt{TOPIC\_BANK.md} and rank them; Rank 1 is the topic you most want to propose.
    \item Fill in every field for each topic, one page per topic. Write in plain, specific sentences, and replace all hint text in italics.
    \item Cite at least \textbf{two sources} per topic in IEEE style for the closest existing work.
    \item Score each topic from 1 to 5 for \textbf{team interest} and \textbf{feasibility} (data access, compute, and skills within one term).
    \item Every member reviews the final version before submission (page \pageref{sec:signoff}).
    \item Grading: 50 points for this submission and 50 points from the peer evaluation (see the rubric).
  \end{enumerate}}

% =============================================================================
%  PART B | THE THREE TOPICS (best idea first)
%  \begin{topic}{rank}{working title}{source lab}{paradigm}{interest}{feasibility}
% =============================================================================

% ------------------------------------------------------------------ TOPIC 1
\begin{topic}{1}{Calamba AdaptiveSignal: Vision-Based Adaptive Traffic Signal Control}{Lab 01}{Computer vision (YOLO), simulation}{5}{3}

\field{Idea (one sentence)}{We will build and evaluate a YOLO-based vehicle detection and virtual stop-line queue-counting system that dynamically adjusts traffic light green times in simulation and on a hardware LED logic prototype for mixed-traffic intersections in Calamba across peak, off-peak, night, and rainy conditions, measured by vehicle queue length, average waiting delay, and detection/control response accuracy.}

\field{Problem it addresses}{Motorists, public utility drivers, and commuters traveling through mixed-traffic intersections in Calamba experience recurring congestion and long waiting queues when traffic flow shifts across peak hours, off-peak periods, night hours, and rainy weather. Fixed-time traffic signal controllers cannot adjust green-light duration to changing lane demand, leaving a practical gap for an adaptive vision-driven signal control workflow evaluated across varied lighting and weather conditions.}

\field{Closest existing work}{Prior work pairs YOLO object detectors with queue or density estimation to adjust signal timing, and uses deep reinforcement learning in traffic simulation to reduce intersection delay. Our approach differs by combining virtual stop-line queue counting across peak, off-peak, night, and rainy conditions in Calamba with both traffic simulation and a physical LED signal-logic prototype.
  \begin{enumerate}\small\setlength{\itemsep}{0pt}
    \item[{[1]}] J. Dinesh C, S. Shrinidhi, S. Amaran, S. K. K, and U. Karthikeyan, ``YOLO-based Traffic Signal Optimization for Intelligent Traffic Flow Management,'' in \textit{Proc. 8th Int. Conf. IoT in Social, Mobile, Analytics and Cloud (I-SMAC)}, Oct. 2024, doi: 10.1109/I-SMAC61858.2024.10714806.
    \item[{[2]}] S. M. A. Shabestary and B. Abdulhai, ``Adaptive Traffic Signal Control With Deep Reinforcement Learning and High Dimensional Sensory Inputs: Case Study and Comprehensive Sensitivity Analyses,'' \textit{IEEE Trans. Intell. Transp. Syst.}, vol. 23, no. 11, pp. 20021--20035, Nov. 2022.
  \end{enumerate}}

\field{Data needed}{Annotated intersection video frames from a Calamba intersection covering peak, off-peak, night, and rainy periods, collected with proper local permission/consent alongside permissive open-access or licensed traffic imagery as needed.}

\field{Compute needed}{\yes~Google Colab \quad \yes~Laptop \quad \yes~Simulator \quad \yes~Device (phone, microcontroller, sensor)\par
  Google Colab GPU for fine-tuning and evaluating YOLO vehicle detectors; laptop for traffic simulation (such as SUMO) and signal timing control logic; microcontroller (Arduino or ESP32) with LEDs for hardware signal state demonstration.}

\field{Biggest risk}{Vehicle detection accuracy can drop during heavy rain or low-light night conditions, and securing clear, properly permitted intersection footage in Calamba can be difficult, which would distort queue counts and signal timing adjustments.}

\field{Explanation of our work}{In Lab 01 (Paradigm scan in Week 1), TeamBCP explored computer vision and simulation paradigms and recorded Calamba AdaptiveSignal in \texttt{TOPIC\_BANK.md} with 5/5 interest and 3/5 feasibility. We defined how YOLO detection and virtual stop-line queue counting can adapt green light intervals in simulation alongside a hardware LED prototype. Portus leads repository administration and PR reviews, Breis leads technical setup and model/simulation implementation, and Cada leads documentation and QA validation.}
\end{topic}

% ------------------------------------------------------------------ TOPIC 2
\begin{topic}{2}{Calamba TransitPredict: Travel Time Prediction and Multimodal Route Recommendation}{Lab 01}{Classical machine learning, graph routing}{5}{4}

\field{Idea (one sentence)}{We will build and evaluate a predictive routing system that estimates corridor travel times using Gradient Boosting and recommends multimodal routes ranked by travel time, fare cost, and transfer count for commuters in Calamba, measured by travel-time prediction error and route ranking quality.}

\field{Problem it addresses}{Commuters and students along Calamba corridors deal with unpredictable travel times during peak hours and rainy weather, without a single tool that balances travel time, fare cost, and transfers across local transport modes. Existing routing options often do not weigh localized transfer trade-offs and time-of-day or weather shifts together for daily commuters.}

\field{Closest existing work}{Existing studies apply boosting and classical machine learning models to forecast travel times and use graph shortest-path algorithms to compute routes. Our approach differs by integrating Gradient Boosting travel-time estimates with multi-criteria route ranking across travel time, fare cost, and transfers for Calamba corridors under peak, off-peak, and rainy conditions.
  \begin{enumerate}\small\setlength{\itemsep}{0pt}
    \item[{[1]}] N. Servos, X. Liu, M. Teucke, and M. Freitag, ``Travel Time Prediction in a Multimodal Freight Transport Relation Using Machine Learning Algorithms,'' \textit{Logistics}, vol. 4, no. 1, art. 1, Dec. 2019, doi: 10.3390/logistics4010001.
    \item[{[2]}] M. S. et al., ``Predicting Estimated Time of Arrival Using Boosting Models,'' in \textit{Proc. Int. Conf. Artif. Intell. Inf. Commun. (ICAIIC)}, 2024.
  \end{enumerate}}

\field{Data needed}{Crowdsourced GPS trip logs and road/transit network data for selected Calamba corridors labeled by peak, off-peak, and rainy conditions, gathered with participant consent or under open/permitted data licenses.}

\field{Compute needed}{\no~Google Colab \quad \yes~Laptop \quad \no~Simulator \quad \no~Device (phone, microcontroller, sensor)\par
  Laptop running Python with scikit-learn / LightGBM / Gradient Boosting for travel-time regression, graph routing, and evaluation.}

\field{Biggest risk}{Collecting enough accurate, representative crowdsourced GPS trajectories across peak, off-peak, and rainy conditions in Calamba can be difficult, which may limit accuracy on less-sampled routes.}

\field{Explanation of our work}{In Lab 01 (Paradigm scan in Week 1), our team surveyed classical machine learning and graph routing paradigms and added Calamba TransitPredict to \texttt{TOPIC\_BANK.md} with 5/5 interest and 4/5 feasibility. We outlined combining Gradient Boosting travel-time estimates with multi-criteria route ranking by travel time, fare cost, and transfers. Portus manages repository workflows and PRs, Breis leads technical implementation of the ML and routing pipeline, and Cada handles documentation and QA checks.}
\end{topic}

% ------------------------------------------------------------------ TOPIC 3
\begin{topic}{3}{Calamba WasteRoute: Municipal Waste Collection Scheduling with ML Forecasting}{Lab 01}{Classical machine learning, greedy optimization}{4}{4}

\field{Idea (one sentence)}{We will build and evaluate a waste collection scheduling system that forecasts district-level waste generation using supervised regression and generates capacity-aware pickup schedules via a greedy allocation algorithm for districts in Calamba, measured by overflow reduction, schedule efficiency, and forecast error.}

\field{Problem it addresses}{Collection crews and residents in Calamba face overflowing collection points during demand spikes and underutilized fixed routes when waste volume is lower. Static, fixed-interval pickup schedules do not adapt to changing district demand, leaving room for a capacity-aware scheduling workflow guided by demand forecasts.}

\field{Closest existing work}{Prior studies apply machine learning regression models to forecast municipal waste generation and use optimization or heuristic methods to schedule waste collection. Our approach differs by coupling supervised regression waste forecasts with a transparent greedy capacity-aware pickup scheduler for Calamba districts compared against fixed-interval baselines.
  \begin{enumerate}\small\setlength{\itemsep}{0pt}
    \item[{[1]}] V. Kre{\v{s}}{\v{n}}{\'a}kov{\'a}, M. Sarnovsk{\'y}, and F. Babi{\v{c}}, ``Forecasting of Municipal Waste Generation Using Machine Learning,'' in \textit{Proc. IEEE 24th World Symp. Appl. Mach. Intell. Inform. (SAMI)}, Jan. 2026, doi: 10.1109/SAMI68106.2026.11420298.
    \item[{[2]}] Y. Zhao, X. Shen, W. Chen, and H.-L. Pan, ``Energy-Efficient Dynamic Vehicle Routing for Waste Collection by Q-Learning-Based Hyperheuristic Particle Swarm Optimization,'' \textit{IEEE Access}, 2023.
  \end{enumerate}}

\field{Data needed}{Historical district waste volume records, temporal and weather features, and fleet/zone capacity parameters obtained through local data permission or documented open/baseline records.}

\field{Compute needed}{\no~Google Colab \quad \yes~Laptop \quad \no~Simulator \quad \no~Device (phone, microcontroller, sensor)\par
  Laptop running Python and scikit-learn for supervised regression forecasting, greedy scheduling simulation, and reporting.}

\field{Biggest risk}{Securing granular, consistent district-level historical waste volume records from local offices can be slow or incomplete, potentially delaying validation or requiring baseline/synthetic testing.}

\field{Explanation of our work}{In Lab 01 (Paradigm scan in Week 1), TeamBCP examined classical machine learning and greedy optimization and logged Calamba WasteRoute in \texttt{TOPIC\_BANK.md} with 4/5 interest and 4/5 feasibility. We defined how supervised regression demand forecasts can drive a greedy pickup scheduler relative to fixed-interval baselines. Portus oversees repository management and PRs, Breis leads technical scripting and model/scheduler prototyping, and Cada leads documentation and QA verification.}
\end{topic}

% =============================================================================
%  PART C | SUMMARY AND SIGN-OFF (the table fills itself from Part B)
% =============================================================================
\clearpage
{\Large\bfseries Ranking Summary\par}\vspace{8pt}
\noindent\begin{tabular}{@{}c p{58mm} l c c c@{}}
  \hline
  \caps{Rank} & \caps{Working title} & \caps{From} & \caps{Interest} & \caps{Feasibility} & \caps{Total} \\ \hline
  1 & \topicfield{title}{1} & \topicfield{lab}{1} & \topicfield{int}{1} & \topicfield{fea}{1} & \the\numexpr\topicfield{int}{1}+\topicfield{fea}{1}\relax \\
  2 & \topicfield{title}{2} & \topicfield{lab}{2} & \topicfield{int}{2} & \topicfield{fea}{2} & \the\numexpr\topicfield{int}{2}+\topicfield{fea}{2}\relax \\
  3 & \topicfield{title}{3} & \topicfield{lab}{3} & \topicfield{int}{3} & \topicfield{fea}{3} & \the\numexpr\topicfield{int}{3}+\topicfield{fea}{3}\relax \\
  \hline
\end{tabular}

\vspace{10pt}
\field{Why Rank 1 is our first choice}{Calamba AdaptiveSignal is our first choice because TeamBCP rated it 5/5 in interest to tackle real mixed-traffic intersection congestion in Calamba through computer vision, simulation, and a hardware LED prototype. Combining YOLO queue counting with simulation and physical signal logic gives our team a concrete, high-impact engineering challenge suited to our division of repository, technical, and QA/documentation responsibilities. Even though its feasibility is scored at 3/5 due to rain/low-light detection and footage access risks, we are prepared to address those constraints systematically. We would switch to Rank 2 (Calamba TransitPredict) if obtaining usable intersection footage or maintaining reliable night/rain detection proves too restrictive within the term.}

\vspace{14pt}
{\large\bfseries Team Sign-off\par}\label{sec:signoff}\vspace{4pt}
We confirm that every member has read this submission, that the ideas are our own, and that every source we used is cited.\par\vspace{10pt}
{\renewcommand{\arraystretch}{2.4}%
\noindent\begin{tabular}{@{}p{72mm}p{48mm}p{30mm}@{}}
  \caps{Member} & \caps{Signature} & \caps{Date} \\ \hline
  \MemberOne   & \writeline{45mm} & \writeline{28mm} \\
  \MemberTwo   & \writeline{45mm} & \writeline{28mm} \\
  \MemberThree & \writeline{45mm} & \writeline{28mm} \\
\end{tabular}}

\vspace{16pt}
\fullbox{\caps{For the instructor}\par\vspace{4pt}
  Decision:\quad \no~Approved as ranked \quad \no~Approved, use Rank \writeline{8mm} \quad \no~Revise and resubmit\par\vspace{10pt}
  Remarks:\par\vspace{12pt}
  \writeline{\linewidth}\par\vspace{12pt}
  \writeline{\linewidth}\par\vspace{14pt}
  Signature \writeline{60mm}\hfill Date \writeline{35mm}}

\end{document}

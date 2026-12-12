# MailMind_AI
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>MailMind AI | Smart Email Triage</title>
    <link rel="stylesheet" href="/static/style.css">
</head>
<body>
    <div class="app">
        <aside class="sidebar">
            <h2>✉ MailMind <span>AI</span></h2>
            <p class="side-label">WORKSPACE</p>
            <nav>
                <a class="active" href="#">▦ Dashboard</a>
                <a href="#">▤ All Tickets</a>
                <a href="#">◷ SLA Monitor</a>
                <a href="#">⚙ Settings</a>
            </nav>
            <div class="sidebar-bottom">AI-powered support operations</div>
        </aside>

        <main class="main">
            <header>
                <div>
                    <p class="eyebrow">WORKSPACE / OVERVIEW</p>
                    <h1>Email Command Center</h1>
                    <p class="muted">Your inbox, intelligently organized.</p>
                </div>
                <div class="header-right">
                    <span class="live-dot">● System Online</span>
                    <button id="refreshBtn" class="secondary-btn">↻ Refresh</button>
                </div>
            </header>

            <section class="metrics">
                <div class="metric-card">
                    <p>Total Tickets</p>
                    <h2 id="totalTickets">0</h2>
                    <span>All incoming issues</span>
                </div>
                <div class="metric-card">
                    <p>Critical Issues</p>
                    <h2 id="criticalTickets">0</h2>
                    <span>Need immediate attention</span>
                </div>
                <div class="metric-card">
                    <p>Open Tickets</p>
                    <h2 id="openTickets">0</h2>
                    <span>Awaiting action</span>
                </div>
                <div class="metric-card">
                    <p>SLA Breached</p>
                    <h2 id="overdueTickets">0</h2>
                    <span>Past response deadline</span>
                </div>
            </section>

            <section class="content-card">
                <div class="section-heading">
                    <div>
                        <h2>Ticket Action Board</h2>
                        <p class="muted">AI-classified emails and recommended actions</p>
                    </div>
                    <button id="sampleBtn" class="secondary-btn">＋ Load Sample Inbox</button>
                </div>

                <div class="toolbar">
                    <input id="searchInput" type="text" placeholder="Search sender, subject or issue...">
                    <select id="statusFilter">
                        <option value="all">All statuses</option>
                        <option value="New">New</option>
                        <option value="Draft Ready">Draft Ready</option>
                        <option value="Ticket Created">Ticket Created</option>
                        <option value="Resolved">Resolved</option>
                    </select>
                </div>

                <div class="table-wrap">
                    <table>
                        <thead>
                            <tr>
                                <th>EMAIL / SENDER</th>
                                <th>INTENT</th>
                                <th>URGENCY</th>
                                <th>SENTIMENT</th>
                                <th>STATUS</th>
                                <th>SLA DEADLINE</th>
                            </tr>
                        </thead>
                        <tbody id="ticketTable">
                            <tr><td colspan="6" class="empty">Loading tickets...</td></tr>
                        </tbody>
                    </table>
                </div>
            </section>

            <section class="content-card ingest-card">
                <div>
                    <h2>Quick Email Triage</h2>
                    <p class="muted">Paste an email and let MailMind AI analyze it.</p>
                </div>
                <input id="senderInput" type="email" placeholder="Sender email address">
                <input id="subjectInput" type="text" placeholder="Email subject">
                <textarea id="emailBody" placeholder="Paste the email content here..."></textarea>
                <button id="analyzeBtn" class="primary-btn">✦ Analyze & Create Ticket</button>
                <p id="message" class="message"></p>
            </section>
        </main>
    </div>

    <script src="/static/app.js"></script>
</body>
</html>

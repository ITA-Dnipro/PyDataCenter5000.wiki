**Goal** 
Deploy VMs with Python agents and initialize the Django project for the central monitoring controller.

## Proposed Team Structure

Subgroup | Members | Responsibilities
-- | -- | --
 VM & Agent Team | 4 students | VirtualBox setup, SSH access, agent creation in Python 2.6
 Django Backend Team | 4 students | Create Django project (Python 3.8), define models and endpoints
 Integration & Comms Team | 2 students | Design initial API contract, test TCP/HTTP communication between agent and Django controller


**Tasks Overview**
<h4> <strong>1. VirtualBox + Agent Setup (VM &amp; Agent Team)</strong></h4>
<ul>
<li>
<p>Install OS (e.g., FreeBSD/Linux) on 3 VMs</p>
</li>
<li>
<p>Configure static IP and SSH access</p>
</li>
<li>
<p>Create <code inline="">agent.py</code> (Python 2.6): collect hostname, IP, uptime</p>
</li>
<li>
<p>Test logging locally</p>
</li>
</ul>
<h4> <strong>2. Django Project Initialization (Backend Team)</strong></h4>
<ul>
<li>
<p>Python 3.8 virtual environment</p>
</li>
<li>
<p><code inline="">django-admin startproject pydata_center</code></p>
</li>
<li>
<p>Create an app: <code inline="">monitoring</code></p>
</li>
<li>
<p>Add models:</p>
<ul>
<li>
<p><code inline="">ServerStatus</code>: hostname, ip, uptime, timestamp</p>
</li>
</ul>
</li>
<li>
<p>Create API endpoint (<code inline="">POST /api/status/</code>) to receive data from agents</p>
</li>
<li>
<p>Use <code inline="">djangorestframework</code> for the API</p>
</li>
</ul>
<h4> <strong>3. Communication Flow (Integration Team)</strong></h4>
<ul>
<li>
<p>Draft the JSON schema agent will send</p>
</li>
</ul>
<pre><code class="language-json">{
  "hostname": "server-1",
  "ip": "192.168.1.101",
  "uptime": "2 days, 4:15",
  "timestamp": "2025-05-16T15:00:00"
}
</code></pre>
<ul>
<li>
<p>Test sending sample POST request from agent to Django backend</p>
</li>
<li>
<p>Verify data saved via Django Admin or DB</p>
</li>
</ul>

<h3> Folder Structure (suggested)</h3>
<pre><code>PyDataCenter/
├── pydata_center/              # Django project
│   ├── settings.py
│   └── urls.py
├── monitoring/                 # Django app
│   ├── models.py
│   ├── views.py
│   └── urls.py
├── agents/
│   └── agent.py                # Python 2.6 client
├── docs/
│   └── sprint_plan.md
└── vagrant/                    # VM setup scripts
</code></pre>

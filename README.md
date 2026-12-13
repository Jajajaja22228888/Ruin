# Ruin
Scrubbers 

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: Arial, sans-serif;
  background: #0f172a;
  color: white;
}

nav {
  display: flex;
  justify-content: space-between;
  padding: 25px 8%;
  background: #111827;
}

nav h2 {
  color: #38bdf8;
}

nav a {
  color: white;
  text-decoration: none;
}

header {
  text-align: center;
  padding: 120px 20px;
}

header h1 {
  font-size: 45px;
  margin-bottom: 20px;
}

header span {
  color: #38bdf8;
}

header p {
  color: #cbd5e1;
  margin-bottom: 30px;
}

.btn {
  background: #38bdf8;
  color: #0f172a;
  padding: 14px 25px;
  border-radius: 8px;
  text-decoration: none;
  font-weight: bold;
}

section {
  padding: 60px 8%;
  text-align: center;
}

.projects {
  display: flex;
  gap: 20px;
  margin-top: 35px;
  flex-wrap: wrap;
}

.card {
  background: #1e293b;
  padding: 30px;
  border-radius: 12px;
  flex: 1;
  min-width: 200px;
  transition: 0.3s;
}

.card:hover {
  transform: translateY(-8px);
  background: #334155;
}

.card p {
  margin-top: 15px;
  color: #cbd5e1;
}

footer {
  text-align: center;
  padding: 25px;
  background: #111827;
  color: #94a3b8;
}

@media (max-width: 600px) {
  header h1 {
    font-size: 32px;
  }
}

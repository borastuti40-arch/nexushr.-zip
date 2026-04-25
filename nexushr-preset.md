# NexusHR — Complete Application Preset
# All files needed to run the app

==================================================
FILE: package.json
==================================================
{
  "name": "nexushr",
  "private": true,
  "version": "1.0.0",
  "type": "module",
  "scripts": {
    "dev": "vite",
    "build": "vite build",
    "preview": "vite preview"
  },
  "dependencies": {
    "react": "^18.2.0",
    "react-dom": "^18.2.0"
  },
  "devDependencies": {
    "@vitejs/plugin-react": "^4.2.1",
    "vite": "^5.0.8"
  }
}

==================================================
FILE: vite.config.js
==================================================
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

export default defineConfig({
  plugins: [react()],
})

==================================================
FILE: index.html
==================================================
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>NexusHR — Employee Intelligence Platform</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.jsx"></script>
  </body>
</html>

==================================================
FILE: src/main.jsx
==================================================
import React from 'react'
import ReactDOM from 'react-dom/client'
import App from './App.jsx'

ReactDOM.createRoot(document.getElementById('root')).render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
)

==================================================
FILE: public/favicon.svg
==================================================
<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 32 32">
  <rect width="32" height="32" rx="8" fill="#6C63FF"/>
  <text x="16" y="22" text-anchor="middle" font-size="18" fill="white">⚡</text>
</svg>


==================================================
FILE: src/App.jsx
==================================================
import { useState } from "react";

const COLORS = {
  bg: "#0A0A0F",
  bgCard: "#111118",
  bgCard2: "#16161F",
  border: "#1E1E2E",
  accent: "#6C63FF",
  accent2: "#00D4AA",
  accent3: "#FF6B6B",
  accent4: "#FFD93D",
  text: "#E8E8F0",
  textMuted: "#8888A8",
  textDim: "#555570",
  success: "#00D4AA",
  warning: "#FFD93D",
  danger: "#FF6B6B",
  info: "#6C63FF",
};

const MOCK_EMPLOYEES = [
  { id: 1, name: "Aria Patel", role: "Senior Engineer", dept: "Engineering", avatar: "AP", status: "active", email: "aria@nexus.io", phone: "+91 98765 43210", location: "Bangalore", joined: "2022-03-15", salary: 120000, manager: "Dev Kumar", rating: 4.8 },
  { id: 2, name: "Dev Kumar", role: "Engineering Lead", dept: "Engineering", avatar: "DK", status: "active", email: "dev@nexus.io", phone: "+91 87654 32109", location: "Mumbai", joined: "2020-07-01", salary: 180000, manager: "CEO", rating: 4.9 },
  { id: 3, name: "Priya Sharma", role: "Product Designer", dept: "Design", avatar: "PS", status: "active", email: "priya@nexus.io", phone: "+91 76543 21098", location: "Delhi", joined: "2021-11-20", salary: 95000, manager: "Riya Nair", rating: 4.7 },
  { id: 4, name: "Rahul Mehta", role: "Data Analyst", dept: "Analytics", avatar: "RM", status: "remote", email: "rahul@nexus.io", phone: "+91 65432 10987", location: "Pune", joined: "2023-01-10", salary: 85000, manager: "Dev Kumar", rating: 4.3 },
  { id: 5, name: "Sanya Gupta", role: "HR Manager", dept: "Human Resources", avatar: "SG", status: "active", email: "sanya@nexus.io", phone: "+91 54321 09876", location: "Chennai", joined: "2019-06-05", salary: 110000, manager: "CEO", rating: 4.6 },
  { id: 6, name: "Riya Nair", role: "Design Lead", dept: "Design", avatar: "RN", status: "on-leave", email: "riya@nexus.io", phone: "+91 43210 98765", location: "Kochi", joined: "2020-02-14", salary: 140000, manager: "CEO", rating: 4.8 },
  { id: 7, name: "Arjun Singh", role: "Backend Engineer", dept: "Engineering", avatar: "AS", status: "active", email: "arjun@nexus.io", phone: "+91 32109 87654", location: "Hyderabad", joined: "2022-08-22", salary: 105000, manager: "Dev Kumar", rating: 4.4 },
  { id: 8, name: "Meera Joshi", role: "Marketing Lead", dept: "Marketing", avatar: "MJ", status: "active", email: "meera@nexus.io", phone: "+91 21098 76543", location: "Ahmedabad", joined: "2021-04-30", salary: 125000, manager: "CEO", rating: 4.5 },
];

const ATTENDANCE_DATA = [
  { date: "Mon", present: 42, absent: 4, late: 2 },
  { date: "Tue", present: 45, absent: 2, late: 1 },
  { date: "Wed", present: 40, absent: 6, late: 2 },
  { date: "Thu", present: 44, absent: 3, late: 1 },
  { date: "Fri", present: 38, absent: 7, late: 3 },
];

const LEAVE_REQUESTS_INIT = [
  { id: 1, employee: "Rahul Mehta", type: "Sick Leave", from: "2025-04-28", to: "2025-04-30", days: 3, status: "pending", reason: "Fever and cold" },
  { id: 2, employee: "Priya Sharma", type: "Casual Leave", from: "2025-05-02", to: "2025-05-03", days: 2, status: "approved", reason: "Personal work" },
  { id: 3, employee: "Arjun Singh", type: "Annual Leave", from: "2025-05-10", to: "2025-05-17", days: 8, status: "pending", reason: "Family vacation" },
  { id: 4, employee: "Meera Joshi", type: "Sick Leave", from: "2025-04-25", to: "2025-04-25", days: 1, status: "approved", reason: "Doctor appointment" },
  { id: 5, employee: "Sanya Gupta", type: "Casual Leave", from: "2025-05-05", to: "2025-05-06", days: 2, status: "rejected", reason: "Personal work" },
];

const PERFORMANCE_DATA = [
  { employee: "Dev Kumar", q1: 95, q2: 92, q3: 97, q4: 96, trend: "up", grade: "A+" },
  { employee: "Aria Patel", q1: 88, q2: 91, q3: 89, q4: 93, trend: "up", grade: "A" },
  { employee: "Riya Nair", q1: 90, q2: 93, q3: 95, q4: 92, trend: "stable", grade: "A" },
  { employee: "Sanya Gupta", q1: 82, q2: 85, q3: 88, q4: 90, trend: "up", grade: "B+" },
  { employee: "Meera Joshi", q1: 86, q2: 84, q3: 87, q4: 89, trend: "up", grade: "B+" },
  { employee: "Arjun Singh", q1: 78, q2: 81, q3: 83, q4: 85, trend: "up", grade: "B" },
  { employee: "Rahul Mehta", q1: 75, q2: 79, q3: 77, q4: 80, trend: "stable", grade: "B" },
];

const avatarColors = [
  ["#6C63FF","#2A2560"],["#00D4AA","#003D30"],["#FF6B6B","#4A1010"],
  ["#FFD93D","#3D3000"],["#4ECDC4","#0D3330"],["#A855F7","#2D0F45"],
  ["#F97316","#3D1A00"],["#06B6D4","#012D35"],
];

function Avatar({ initials, size = 36, index = 0 }) {
  const [bg, text] = avatarColors[index % avatarColors.length];
  return (
    <div style={{
      width: size, height: size, borderRadius: "50%",
      background: bg, color: text,
      display: "flex", alignItems: "center", justifyContent: "center",
      fontSize: size * 0.35, fontWeight: 700, flexShrink: 0,
      border: `2px solid ${text}40`,
    }}>{initials}</div>
  );
}

function StatusBadge({ status }) {
  const map = {
    active: { bg: "#00D4AA20", color: "#00D4AA", label: "Active" },
    remote: { bg: "#6C63FF20", color: "#6C63FF", label: "Remote" },
    "on-leave": { bg: "#FFD93D20", color: "#FFD93D", label: "On Leave" },
    pending: { bg: "#FFD93D20", color: "#FFD93D", label: "Pending" },
    approved: { bg: "#00D4AA20", color: "#00D4AA", label: "Approved" },
    rejected: { bg: "#FF6B6B20", color: "#FF6B6B", label: "Rejected" },
  };
  const s = map[status] || map.active;
  return (
    <span style={{
      background: s.bg, color: s.color, fontSize: 11, fontWeight: 600,
      padding: "3px 10px", borderRadius: 20, border: `1px solid ${s.color}30`,
    }}>{s.label}</span>
  );
}

function Card({ children, style = {}, span = 1 }) {
  return (
    <div style={{
      background: COLORS.bgCard,
      border: `1px solid ${COLORS.border}`,
      borderRadius: 16,
      padding: "1.25rem",
      gridColumn: `span ${span}`,
      ...style,
    }}>{children}</div>
  );
}

function MiniBar({ val, max = 100, color = COLORS.accent }) {
  return (
    <div style={{ background: "#ffffff10", borderRadius: 4, height: 6, overflow: "hidden", width: "100%" }}>
      <div style={{ width: `${(val / max) * 100}%`, height: "100%", background: color, borderRadius: 4, transition: "width 0.6s ease" }} />
    </div>
  );
}

function Sparkline({ data, color = COLORS.accent }) {
  const max = Math.max(...data), min = Math.min(...data);
  const range = max - min || 1;
  const w = 80, h = 32;
  const pts = data.map((v, i) => `${(i / (data.length - 1)) * w},${h - ((v - min) / range) * (h - 4) - 2}`).join(" ");
  return (
    <svg width={w} height={h} style={{ overflow: "visible" }}>
      <polyline points={pts} fill="none" stroke={color} strokeWidth={2} strokeLinecap="round" strokeLinejoin="round" />
      <circle cx={(data.length - 1) / (data.length - 1) * w} cy={h - ((data[data.length - 1] - min) / range) * (h - 4) - 2} r={3} fill={color} />
    </svg>
  );
}

// ── LOGIN ──
function LoginPage({ onLogin }) {
  const [email, setEmail] = useState("admin@nexus.io");
  const [pass, setPass] = useState("admin123");
  const [err, setErr] = useState("");
  const [loading, setLoading] = useState(false);

  const handle = () => {
    setLoading(true); setErr("");
    setTimeout(() => {
      if (email === "admin@nexus.io" && pass === "admin123") onLogin({ name: "Admin User", role: "Administrator", avatar: "AU" });
      else { setErr("Invalid credentials. Use admin@nexus.io / admin123"); setLoading(false); }
    }, 900);
  };

  return (
    <div style={{ minHeight: "100vh", background: COLORS.bg, display: "flex", alignItems: "center", justifyContent: "center", position: "relative", overflow: "hidden" }}>
      <div style={{ position: "absolute", inset: 0, display: "grid", gridTemplateColumns: "repeat(6,1fr)", gridTemplateRows: "repeat(4,1fr)", gap: 8, padding: 8, opacity: 0.07 }}>
        {[...Array(24)].map((_, i) => <div key={i} style={{ background: i % 5 === 0 ? COLORS.accent : i % 7 === 0 ? COLORS.accent2 : "#1E1E2E", borderRadius: 12 }} />)}
      </div>
      <div style={{ position: "relative", width: 420, background: COLORS.bgCard, border: `1px solid ${COLORS.border}`, borderRadius: 24, padding: "2.5rem", boxShadow: "0 40px 80px #00000080" }}>
        <div style={{ display: "flex", alignItems: "center", gap: 12, marginBottom: "2rem" }}>
          <div style={{ width: 44, height: 44, background: `linear-gradient(135deg, ${COLORS.accent}, ${COLORS.accent2})`, borderRadius: 12, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 22 }}>⚡</div>
          <div>
            <div style={{ fontFamily: "'Space Grotesk', sans-serif", fontWeight: 700, fontSize: 20, color: COLORS.text }}>NexusHR</div>
            <div style={{ fontSize: 12, color: COLORS.textMuted }}>Employee Intelligence Platform</div>
          </div>
        </div>
        <h2 style={{ color: COLORS.text, fontFamily: "'Space Grotesk', sans-serif", fontWeight: 600, fontSize: 22, margin: "0 0 0.25rem" }}>Welcome back</h2>
        <p style={{ color: COLORS.textMuted, fontSize: 13, margin: "0 0 1.75rem" }}>Sign in to your dashboard</p>
        <div style={{ marginBottom: "1rem" }}>
          <label style={{ fontSize: 12, color: COLORS.textMuted, fontWeight: 500 }}>EMAIL</label>
          <input value={email} onChange={e => setEmail(e.target.value)} type="email" style={{ width: "100%", marginTop: 6, background: COLORS.bgCard2, border: `1px solid ${COLORS.border}`, borderRadius: 10, padding: "11px 14px", color: COLORS.text, fontSize: 14, outline: "none", boxSizing: "border-box" }} />
        </div>
        <div style={{ marginBottom: "1.5rem" }}>
          <label style={{ fontSize: 12, color: COLORS.textMuted, fontWeight: 500 }}>PASSWORD</label>
          <input value={pass} onChange={e => setPass(e.target.value)} type="password" onKeyDown={e => e.key === "Enter" && handle()} style={{ width: "100%", marginTop: 6, background: COLORS.bgCard2, border: `1px solid ${COLORS.border}`, borderRadius: 10, padding: "11px 14px", color: COLORS.text, fontSize: 14, outline: "none", boxSizing: "border-box" }} />
        </div>
        {err && <div style={{ background: "#FF6B6B15", border: "1px solid #FF6B6B40", borderRadius: 10, padding: "10px 14px", color: COLORS.danger, fontSize: 13, marginBottom: "1rem" }}>{err}</div>}
        <button onClick={handle} disabled={loading} style={{ width: "100%", padding: "13px", background: loading ? "#333" : `linear-gradient(135deg, ${COLORS.accent}, ${COLORS.accent2})`, border: "none", borderRadius: 12, color: "#fff", fontWeight: 700, fontSize: 15, cursor: loading ? "default" : "pointer" }}>
          {loading ? "Signing in..." : "Sign In →"}
        </button>
        <p style={{ textAlign: "center", fontSize: 12, color: COLORS.textDim, marginTop: "1.5rem", margin: "1.5rem 0 0" }}>Demo: admin@nexus.io / admin123</p>
      </div>
    </div>
  );
}

// ── SIDEBAR ──
const NAV_ITEMS = [
  { id: "dashboard", icon: "▦", label: "Dashboard" },
  { id: "employees", icon: "◉", label: "Directory" },
  { id: "attendance", icon: "◷", label: "Attendance" },
  { id: "leave", icon: "✦", label: "Leave" },
  { id: "performance", icon: "▲", label: "Performance" },
  { id: "profile", icon: "◈", label: "My Profile" },
];

function Sidebar({ active, setActive, user, onLogout }) {
  return (
    <div style={{ width: 220, minWidth: 220, background: COLORS.bgCard, borderRight: `1px solid ${COLORS.border}`, display: "flex", flexDirection: "column", padding: "1.25rem 0", flexShrink: 0, height: "100vh", boxSizing: "border-box" }}>
      <div style={{ padding: "0 1.25rem 1.5rem", borderBottom: `1px solid ${COLORS.border}` }}>
        <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
          <div style={{ width: 36, height: 36, background: `linear-gradient(135deg, ${COLORS.accent}, ${COLORS.accent2})`, borderRadius: 10, display: "flex", alignItems: "center", justifyContent: "center", fontSize: 18, flexShrink: 0 }}>⚡</div>
          <div>
            <div style={{ fontFamily: "'Space Grotesk', sans-serif", fontWeight: 700, fontSize: 16, color: COLORS.text }}>NexusHR</div>
            <div style={{ fontSize: 10, color: COLORS.textMuted }}>v2.0 Enterprise</div>
          </div>
        </div>
      </div>
      <nav style={{ flex: 1, padding: "1rem 0.75rem", overflowY: "auto" }}>
        {NAV_ITEMS.map(item => (
          <button key={item.id} onClick={() => setActive(item.id)} style={{
            width: "100%", display: "flex", alignItems: "center", gap: 12,
            padding: "10px 12px", borderRadius: 10, border: "none", cursor: "pointer",
            background: active === item.id ? `${COLORS.accent}20` : "transparent",
            color: active === item.id ? COLORS.accent : COLORS.textMuted,
            marginBottom: 2, transition: "all 0.15s", fontFamily: "inherit",
          }}>
            <span style={{ fontSize: 16, width: 20, textAlign: "center", flexShrink: 0 }}>{item.icon}</span>
            <span style={{ fontSize: 14, fontWeight: active === item.id ? 600 : 400 }}>{item.label}</span>
            {active === item.id && <div style={{ marginLeft: "auto", width: 4, height: 4, borderRadius: "50%", background: COLORS.accent }} />}
          </button>
        ))}
      </nav>
      <div style={{ padding: "1rem 0.75rem", borderTop: `1px solid ${COLORS.border}` }}>
        <div style={{ display: "flex", alignItems: "center", gap: 10, padding: "8px 12px", borderRadius: 10, background: COLORS.bgCard2, marginBottom: 8 }}>
          <Avatar initials={user.avatar} size={30} index={0} />
          <div style={{ overflow: "hidden" }}>
            <div style={{ fontSize: 13, fontWeight: 600, color: COLORS.text, whiteSpace: "nowrap", overflow: "hidden", textOverflow: "ellipsis" }}>{user.name}</div>
            <div style={{ fontSize: 11, color: COLORS.textMuted }}>{user.role}</div>
          </div>
        </div>
        <button onClick={onLogout} style={{ width: "100%", padding: "9px", background: "#FF6B6B15", border: "1px solid #FF6B6B30", borderRadius: 10, color: COLORS.danger, fontSize: 13, fontWeight: 500, cursor: "pointer", fontFamily: "inherit" }}>Sign Out</button>
      </div>
    </div>
  );
}

// ── DASHBOARD ──
function Dashboard() {
  const stats = [
    { label: "Total Employees", value: "248", change: "+12", up: true, color: COLORS.accent, data: [210,218,225,230,238,245,248] },
    { label: "Present Today", value: "192", change: "+5", up: true, color: COLORS.accent2, data: [175,180,185,183,188,190,192] },
    { label: "On Leave", value: "18", change: "-3", up: false, color: COLORS.warning, data: [25,23,22,20,21,19,18] },
    { label: "Open Positions", value: "24", change: "+4", up: true, color: COLORS.accent3, data: [18,19,20,21,22,23,24] },
  ];
  const depts = [
    { name: "Engineering", count: 89, pct: 72 },
    { name: "Design", count: 34, pct: 58 },
    { name: "Marketing", count: 45, pct: 85 },
    { name: "HR", count: 18, pct: 90 },
    { name: "Analytics", count: 28, pct: 65 },
    { name: "Sales", count: 34, pct: 78 },
  ];
  const deptColors = [COLORS.accent, COLORS.accent2, COLORS.accent3, COLORS.warning, "#A855F7", "#06B6D4"];

  return (
    <div>
      <div style={{ marginBottom: "1.5rem" }}>
        <h1 style={{ fontFamily: "'Space Grotesk', sans-serif", fontWeight: 700, fontSize: 24, color: COLORS.text, margin: 0 }}>Dashboard</h1>
        <p style={{ color: COLORS.textMuted, margin: "4px 0 0", fontSize: 13 }}>Friday, April 24, 2026</p>
      </div>
      <div style={{ display: "grid", gridTemplateColumns: "repeat(4, 1fr)", gap: 12 }}>
        {stats.map((s, i) => (
          <Card key={i}>
            <div style={{ display: "flex", justifyContent: "space-between", alignItems: "flex-start" }}>
              <div>
                <div style={{ fontSize: 12, color: COLORS.textMuted, marginBottom: 8, fontWeight: 500 }}>{s.label}</div>
                <div style={{ fontSize: 28, fontWeight: 700, color: COLORS.text, fontFamily: "'Space Grotesk', sans-serif" }}>{s.value}</div>
                <div style={{ fontSize: 12, color: s.up ? COLORS.success : COLORS.danger, marginTop: 4 }}>{s.up ? "↑" : "↓"} {s.change} this month</div>
              </div>
              <Sparkline data={s.data} color={s.color} />
            </div>
          </Card>
        ))}

        <Card span={2} style={{ gridColumn: "span 2" }}>
          <h3 style={{ color: COLORS.text, fontWeight: 600, fontSize: 15, margin: "0 0 1rem" }}>Weekly Attendance</h3>
          <div style={{ display: "flex", alignItems: "flex-end", gap: 16, height: 120 }}>
            {ATTENDANCE_DATA.map((d, i) => (
              <div key={i} style={{ flex: 1, display: "flex", flexDirection: "column", alignItems: "center", gap: 4 }}>
                <div style={{ width: "100%", display: "flex", flexDirection: "column", gap: 2, justifyContent: "flex-end", height: 90 }}>
                  {[{ v: d.present, c: COLORS.accent2 }, { v: d.late, c: COLORS.warning }, { v: d.absent, c: COLORS.danger }].map((b, j) => (
                    <div key={j} style={{ width: "100%", height: (b.v / 50) * 60, background: b.c, borderRadius: 3, minHeight: 3, opacity: 0.9 }} />
                  ))}
                </div>
                <div style={{ fontSize: 11, color: COLORS.textMuted }}>{d.date}</div>
              </div>
            ))}
          </div>
          <div style={{ display: "flex", gap: 16, marginTop: 12 }}>
            {[["Present", COLORS.accent2], ["Late", COLORS.warning], ["Absent", COLORS.danger]].map(([l, c]) => (
              <div key={l} style={{ display: "flex", alignItems: "center", gap: 6, fontSize: 12, color: COLORS.textMuted }}>
                <div style={{ width: 8, height: 8, background: c, borderRadius: 2 }} />{l}
              </div>
            ))}
          </div>
        </Card>

        <Card span={2} style={{ gridColumn: "span 2" }}>
          <h3 style={{ color: COLORS.text, fontWeight: 600, fontSize: 15, margin: "0 0 1rem" }}>Department Headcount</h3>
          <div style={{ display: "flex", flexDirection: "column", gap: 10 }}>
            {depts.map((d, i) => (
              <div key={i}>
                <div style={{ display: "flex", justifyContent: "space-between", marginBottom: 4, fontSize: 13 }}>
                  <span style={{ color: COLORS.text }}>{d.name}</span>
                  <span style={{ color: COLORS.textMuted }}>{d.count}</span>
                </div>
                <MiniBar val={d.pct} color={deptColors[i]} />
              </div>
            ))}
          </div>
        </Card>

        <Card span={2} style={{ gridColumn: "span 2" }}>
          <h3 style={{ color: COLORS.text, fontWeight: 600, fontSize: 15, margin: "0 0 1rem" }}>Recent Activity</h3>
          {[
            { action: "New hire: Kavya Reddy", time: "2h ago", icon: "◉", color: COLORS.accent2 },
            { action: "Leave approved: Priya Sharma", time: "4h ago", icon: "✦", color: COLORS.accent },
            { action: "Review submitted: Arjun Singh", time: "6h ago", icon: "▲", color: COLORS.warning },
            { action: "Attendance alert: 3 late arrivals", time: "8h ago", icon: "◷", color: COLORS.danger },
            { action: "Profile updated: Rahul Mehta", time: "1d ago", icon: "◈", color: COLORS.textMuted },
          ].map((a, i) => (
            <div key={i} style={{ display: "flex", alignItems: "center", gap: 12, padding: "8px 0", borderBottom: i < 4 ? `1px solid ${COLORS.border}` : "none" }}>
              <div style={{ width: 32, height: 32, borderRadius: 8, background: `${a.color}20`, display: "flex", alignItems: "center", justifyContent: "center", color: a.color, fontSize: 14, flexShrink: 0 }}>{a.icon}</div>
              <div style={{ flex: 1 }}>
                <div style={{ fontSize: 13, color: COLORS.text }}>{a.action}</div>
                <div style={{ fontSize: 11, color: COLORS.textDim }}>{a.time}</div>
              </div>
            </div>
          ))}
        </Card>

        <Card span={2} style={{ gridColumn: "span 2" }}>
          <h3 style={{ color: COLORS.text, fontWeight: 600, fontSize: 15, margin: "0 0 1rem" }}>Top Performers</h3>
          {MOCK_EMPLOYEES.slice(0, 4).map((e, i) => (
            <div key={e.id} style={{ display: "flex", alignItems: "center", gap: 12, padding: "8px 0", borderBottom: i < 3 ? `1px solid ${COLORS.border}` : "none" }}>
              <div style={{ fontSize: 14, color: COLORS.textDim, width: 18, textAlign: "center" }}>#{i + 1}</div>
              <Avatar initials={e.avatar} size={32} index={i} />
              <div style={{ flex: 1 }}>
                <div style={{ fontSize: 13, fontWeight: 500, color: COLORS.text }}>{e.name}</div>
                <div style={{ fontSize: 11, color: COLORS.textMuted }}>{e.role}</div>
              </div>
              <div style={{ fontSize: 13, fontWeight: 700, color: COLORS.accent2 }}>{e.rating}</div>
            </div>
          ))}
        </Card>
      </div>
    </div>
  );
}

// ── EMPLOYEE DIRECTORY ──
function EmployeeDirectory() {
  const [search, setSearch] = useState("");
  const [deptFilter, setDeptFilter] = useState("All");
  const [selected, setSelected] = useState(null);

  const depts = ["All", ...new Set(MOCK_EMPLOYEES.map(e => e.dept))];
  const filtered = MOCK_EMPLOYEES.filter(e =>
    (deptFilter === "All" || e.dept === deptFilter) &&
    (e.name.toLowerCase().includes(search.toLowerCase()) || e.role.toLowerCase().includes(search.toLowerCase()))
  );

  if (selected) return (
    <div>
      <button onClick={() => setSelected(null)} style={{ background: "transparent", border: "none", color: COLORS.accent, cursor: "pointer", fontSize: 14, marginBottom: "1.5rem", padding: 0, display: "flex", alignItems: "center", gap: 6, fontFamily: "inherit" }}>← Back to Directory</button>
      <div style={{ display: "grid", gridTemplateColumns: "1fr 2fr", gap: 16 }}>
        <Card style={{ textAlign: "center", padding: "2rem 1.25rem" }}>
          <div style={{ display: "flex", justifyContent: "center" }}><Avatar initials={selected.avatar} size={72} index={MOCK_EMPLOYEES.indexOf(selected)} /></div>
          <div style={{ marginTop: 16 }}>
            <div style={{ fontFamily: "'Space Grotesk', sans-serif", fontWeight: 700, fontSize: 20, color: COLORS.text }}>{selected.name}</div>
            <div style={{ fontSize: 14, color: COLORS.textMuted, marginTop: 4 }}>{selected.role}</div>
            <div style={{ marginTop: 12 }}><StatusBadge status={selected.status} /></div>
          </div>
          <div style={{ marginTop: 24, display: "grid", gridTemplateColumns: "1fr 1fr", gap: 8 }}>
            {[["Dept", selected.dept], ["Location", selected.location]].map(([k, v]) => (
              <div key={k} style={{ background: COLORS.bgCard2, borderRadius: 10, padding: "10px" }}>
                <div style={{ fontSize: 11, color: COLORS.textMuted }}>{k}</div>
                <div style={{ fontSize: 13, fontWeight: 600, color: COLORS.text, marginTop: 2 }}>{v}</div>
              </div>
            ))}
          </div>
        </Card>
        <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 12, alignContent: "start" }}>
          {[
            ["Email", selected.email, COLORS.accent],
            ["Phone", selected.phone, COLORS.accent2],
            ["Manager", selected.manager, COLORS.warning],
            ["Joined", selected.joined, COLORS.textMuted],
            ["Salary", `₹${selected.salary.toLocaleString()}`, COLORS.success],
            ["Rating", `${selected.rating} / 5.0`, COLORS.accent3],
          ].map(([k, v, c]) => (
            <Card key={k}>
              <div style={{ fontSize: 12, color: COLORS.textMuted, marginBottom: 6 }}>{k}</div>
              <div style={{ fontSize: 15, fontWeight: 600, color: c }}>{v}</div>
            </Card>
          ))}
          <Card span={2} style={{ gridColumn: "span 2" }}>
            <div style={{ fontSize: 13, color: COLORS.textMuted, marginBottom: 8 }}>Performance Score</div>
            <MiniBar val={selected.rating * 20} color={COLORS.accent} />
            <div style={{ display: "flex", justifyContent: "space-between", fontSize: 12, color: COLORS.textMuted, marginTop: 6 }}>
              <span>0</span><span style={{ color: COLORS.accent, fontWeight: 600 }}>{selected.rating * 20}%</span><span>100</span>
            </div>
          </Card>
        </div>
      </div>
    </div>
  );

  return (
    <div>
      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: "1.5rem" }}>
        <div>
          <h1 style={{ fontFamily: "'Space Grotesk', sans-serif", fontWeight: 700, fontSize: 24, color: COLORS.text, margin: 0 }}>Employee Directory</h1>
          <p style={{ color: COLORS.textMuted, margin: "4px 0 0", fontSize: 13 }}>{filtered.length} employees</p>
        </div>
        <input value={search} onChange={e => setSearch(e.target.value)} placeholder="Search employees..." style={{ background: COLORS.bgCard, border: `1px solid ${COLORS.border}`, borderRadius: 10, padding: "9px 14px", color: COLORS.text, fontSize: 13, width: 220, outline: "none" }} />
      </div>
      <div style={{ display: "flex", gap: 8, marginBottom: "1.25rem", flexWrap: "wrap" }}>
        {depts.map(d => (
          <button key={d} onClick={() => setDeptFilter(d)} style={{ padding: "6px 14px", borderRadius: 20, border: "none", cursor: "pointer", background: deptFilter === d ? COLORS.accent : COLORS.bgCard2, color: deptFilter === d ? "#fff" : COLORS.textMuted, fontSize: 13, fontWeight: deptFilter === d ? 600 : 400, fontFamily: "inherit" }}>{d}</button>
        ))}
      </div>
      <div style={{ display: "grid", gridTemplateColumns: "repeat(4, 1fr)", gap: 12 }}>
        {filtered.map((e, i) => (
          <Card key={e.id} style={{ cursor: "pointer" }} onClick={() => setSelected(e)}>
            <div style={{ display: "flex", flexDirection: "column", alignItems: "center", textAlign: "center", gap: 10 }}>
              <Avatar initials={e.avatar} size={48} index={i} />
              <div>
                <div style={{ fontWeight: 600, fontSize: 14, color: COLORS.text }}>{e.name}</div>
                <div style={{ fontSize: 12, color: COLORS.textMuted, marginTop: 2 }}>{e.role}</div>
              </div>
              <StatusBadge status={e.status} />
              <div style={{ fontSize: 12, color: COLORS.textDim }}>{e.dept}</div>
            </div>
          </Card>
        ))}
      </div>
    </div>
  );
}

// ── ATTENDANCE ──
function AttendanceManagement() {
  const today = MOCK_EMPLOYEES.map((e, idx) => ({
    ...e,
    checkIn: `${8 + (idx % 2)}:${idx % 3 === 0 ? "00" : "30"}`,
    checkOut: `${17 + (idx % 2)}:${idx % 2 === 0 ? "00" : "30"}`,
    attendStatus: ["present","present","present","late","absent"][idx % 5],
  }));
  const counts = {
    present: today.filter(e => e.attendStatus === "present").length,
    late: today.filter(e => e.attendStatus === "late").length,
    absent: today.filter(e => e.attendStatus === "absent").length,
  };

  return (
    <div>
      <h1 style={{ fontFamily: "'Space Grotesk', sans-serif", fontWeight: 700, fontSize: 24, color: COLORS.text, margin: "0 0 1.5rem" }}>Attendance Management</h1>
      <div style={{ display: "grid", gridTemplateColumns: "repeat(4, 1fr)", gap: 12, marginBottom: 16 }}>
        {[["Total", MOCK_EMPLOYEES.length, COLORS.accent, "◉"], ["Present", counts.present, COLORS.accent2, "✓"], ["Late", counts.late, COLORS.warning, "◷"], ["Absent", counts.absent, COLORS.danger, "✕"]].map(([l, v, c, ic]) => (
          <Card key={l}>
            <div style={{ display: "flex", alignItems: "center", gap: 12 }}>
              <div style={{ width: 40, height: 40, borderRadius: 10, background: `${c}20`, display: "flex", alignItems: "center", justifyContent: "center", color: c, fontSize: 18 }}>{ic}</div>
              <div>
                <div style={{ fontSize: 12, color: COLORS.textMuted }}>{l}</div>
                <div style={{ fontSize: 22, fontWeight: 700, color: COLORS.text, fontFamily: "'Space Grotesk', sans-serif" }}>{v}</div>
              </div>
            </div>
          </Card>
        ))}
      </div>
      <Card>
        <h3 style={{ color: COLORS.text, fontWeight: 600, fontSize: 15, margin: "0 0 1rem" }}>Today's Attendance Log</h3>
        <div style={{ overflowX: "auto" }}>
          <table style={{ width: "100%", borderCollapse: "collapse", fontSize: 13 }}>
            <thead>
              <tr>
                {["Employee", "Department", "Check In", "Check Out", "Status"].map(h => (
                  <th key={h} style={{ textAlign: "left", padding: "8px 12px", color: COLORS.textMuted, fontWeight: 500, borderBottom: `1px solid ${COLORS.border}`, fontSize: 12 }}>{h}</th>
                ))}
              </tr>
            </thead>
            <tbody>
              {today.map((e, i) => (
                <tr key={e.id} style={{ borderBottom: `1px solid ${COLORS.border}30` }}>
                  <td style={{ padding: "10px 12px" }}>
                    <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
                      <Avatar initials={e.avatar} size={28} index={i} />
                      <span style={{ color: COLORS.text, fontWeight: 500 }}>{e.name}</span>
                    </div>
                  </td>
                  <td style={{ padding: "10px 12px", color: COLORS.textMuted }}>{e.dept}</td>
                  <td style={{ padding: "10px 12px", color: e.attendStatus === "late" ? COLORS.warning : COLORS.text }}>{e.attendStatus === "absent" ? "—" : e.checkIn}</td>
                  <td style={{ padding: "10px 12px", color: COLORS.textMuted }}>{e.attendStatus === "absent" ? "—" : e.checkOut}</td>
                  <td style={{ padding: "10px 12px" }}>
                    <StatusBadge status={e.attendStatus === "present" ? "active" : e.attendStatus === "late" ? "remote" : "rejected"} />
                  </td>
                </tr>
              ))}
            </tbody>
          </table>
        </div>
      </Card>
    </div>
  );
}

// ── LEAVE MANAGEMENT ──
function LeaveManagement() {
  const [leaves, setLeaves] = useState(LEAVE_REQUESTS_INIT);
  const [showForm, setShowForm] = useState(false);
  const [form, setForm] = useState({ type: "Sick Leave", from: "", to: "", reason: "" });

  const handle = (id, action) => setLeaves(prev => prev.map(l => l.id === id ? { ...l, status: action } : l));

  const submitLeave = () => {
    setLeaves(prev => [...prev, { id: prev.length + 1, employee: "Admin User", type: form.type, from: form.from, to: form.to, days: 1, status: "pending", reason: form.reason }]);
    setShowForm(false);
    setForm({ type: "Sick Leave", from: "", to: "", reason: "" });
  };

  return (
    <div>
      <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: "1.5rem" }}>
        <h1 style={{ fontFamily: "'Space Grotesk', sans-serif", fontWeight: 700, fontSize: 24, color: COLORS.text, margin: 0 }}>Leave Management</h1>
        <button onClick={() => setShowForm(!showForm)} style={{ padding: "9px 18px", background: COLORS.accent, border: "none", borderRadius: 10, color: "#fff", fontSize: 14, fontWeight: 600, cursor: "pointer", fontFamily: "inherit" }}>+ Apply Leave</button>
      </div>
      {showForm && (
        <Card style={{ marginBottom: 16 }}>
          <h3 style={{ color: COLORS.text, margin: "0 0 1rem", fontSize: 16, fontWeight: 600 }}>Apply for Leave</h3>
          <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr 1fr", gap: 12 }}>
            <div>
              <label style={{ fontSize: 12, color: COLORS.textMuted, fontWeight: 500 }}>LEAVE TYPE</label>
              <select value={form.type} onChange={e => setForm(p => ({ ...p, type: e.target.value }))} style={{ width: "100%", marginTop: 6, background: COLORS.bgCard2, border: `1px solid ${COLORS.border}`, borderRadius: 8, padding: "9px 12px", color: COLORS.text, fontSize: 13, outline: "none" }}>
                {["Sick Leave", "Casual Leave", "Annual Leave", "Emergency Leave"].map(t => <option key={t} style={{ background: COLORS.bgCard2 }}>{t}</option>)}
              </select>
            </div>
            <div>
              <label style={{ fontSize: 12, color: COLORS.textMuted, fontWeight: 500 }}>FROM</label>
              <input type="date" value={form.from} onChange={e => setForm(p => ({ ...p, from: e.target.value }))} style={{ width: "100%", marginTop: 6, background: COLORS.bgCard2, border: `1px solid ${COLORS.border}`, borderRadius: 8, padding: "9px 12px", color: COLORS.text, fontSize: 13, outline: "none", boxSizing: "border-box" }} />
            </div>
            <div>
              <label style={{ fontSize: 12, color: COLORS.textMuted, fontWeight: 500 }}>TO</label>
              <input type="date" value={form.to} onChange={e => setForm(p => ({ ...p, to: e.target.value }))} style={{ width: "100%", marginTop: 6, background: COLORS.bgCard2, border: `1px solid ${COLORS.border}`, borderRadius: 8, padding: "9px 12px", color: COLORS.text, fontSize: 13, outline: "none", boxSizing: "border-box" }} />
            </div>
            <div style={{ gridColumn: "span 3" }}>
              <label style={{ fontSize: 12, color: COLORS.textMuted, fontWeight: 500 }}>REASON</label>
              <textarea value={form.reason} onChange={e => setForm(p => ({ ...p, reason: e.target.value }))} rows={2} style={{ width: "100%", marginTop: 6, background: COLORS.bgCard2, border: `1px solid ${COLORS.border}`, borderRadius: 8, padding: "9px 12px", color: COLORS.text, fontSize: 13, resize: "none", outline: "none", boxSizing: "border-box" }} />
            </div>
          </div>
          <div style={{ display: "flex", gap: 10, marginTop: 12 }}>
            <button onClick={submitLeave} style={{ padding: "9px 20px", background: COLORS.accent, border: "none", borderRadius: 8, color: "#fff", fontSize: 13, fontWeight: 600, cursor: "pointer", fontFamily: "inherit" }}>Submit Request</button>
            <button onClick={() => setShowForm(false)} style={{ padding: "9px 20px", background: "transparent", border: `1px solid ${COLORS.border}`, borderRadius: 8, color: COLORS.textMuted, fontSize: 13, cursor: "pointer", fontFamily: "inherit" }}>Cancel</button>
          </div>
        </Card>
      )}
      <div style={{ display: "grid", gridTemplateColumns: "repeat(4, 1fr)", gap: 12, marginBottom: 16 }}>
        {[["Pending", leaves.filter(l => l.status === "pending").length, COLORS.warning],
          ["Approved", leaves.filter(l => l.status === "approved").length, COLORS.success],
          ["Rejected", leaves.filter(l => l.status === "rejected").length, COLORS.danger],
          ["Total", leaves.length, COLORS.accent]].map(([l, v, c]) => (
          <Card key={l}>
            <div style={{ fontSize: 12, color: COLORS.textMuted }}>{l}</div>
            <div style={{ fontSize: 28, fontWeight: 700, color: c, fontFamily: "'Space Grotesk', sans-serif", marginTop: 6 }}>{v}</div>
          </Card>
        ))}
      </div>
      <Card>
        <h3 style={{ color: COLORS.text, fontWeight: 600, fontSize: 15, margin: "0 0 1rem" }}>Leave Requests</h3>
        {leaves.map((l, i) => (
          <div key={l.id} style={{ display: "flex", alignItems: "center", gap: 14, padding: "12px 0", borderBottom: i < leaves.length - 1 ? `1px solid ${COLORS.border}` : "none" }}>
            <Avatar initials={l.employee.split(" ").map(n => n[0]).join("").slice(0, 2)} size={36} index={i} />
            <div style={{ flex: 1 }}>
              <div style={{ display: "flex", alignItems: "center", gap: 10 }}>
                <span style={{ fontWeight: 600, fontSize: 14, color: COLORS.text }}>{l.employee}</span>
                <StatusBadge status={l.status} />
              </div>
              <div style={{ fontSize: 12, color: COLORS.textMuted, marginTop: 3 }}>
                {l.type} · {l.from} to {l.to} · {l.days} day{l.days > 1 ? "s" : ""} · {l.reason}
              </div>
            </div>
            {l.status === "pending" && (
              <div style={{ display: "flex", gap: 8 }}>
                <button onClick={() => handle(l.id, "approved")} style={{ padding: "6px 14px", background: `${COLORS.success}20`, border: `1px solid ${COLORS.success}40`, borderRadius: 8, color: COLORS.success, fontSize: 12, cursor: "pointer", fontWeight: 600, fontFamily: "inherit" }}>Approve</button>
                <button onClick={() => handle(l.id, "rejected")} style={{ padding: "6px 14px", background: `${COLORS.danger}20`, border: `1px solid ${COLORS.danger}40`, borderRadius: 8, color: COLORS.danger, fontSize: 12, cursor: "pointer", fontWeight: 600, fontFamily: "inherit" }}>Reject</button>
              </div>
            )}
          </div>
        ))}
      </Card>
    </div>
  );
}

// ── PERFORMANCE ──
function PerformanceReview() {
  const [selected, setSelected] = useState(null);
  const gradeColor = g => g.startsWith("A") ? COLORS.accent2 : g.startsWith("B") ? COLORS.accent : COLORS.warning;

  if (selected) {
    const emp = PERFORMANCE_DATA.find(e => e.employee === selected);
    const quarters = ["Q1", "Q2", "Q3", "Q4"];
    const scores = [emp.q1, emp.q2, emp.q3, emp.q4];
    return (
      <div>
        <button onClick={() => setSelected(null)} style={{ background: "transparent", border: "none", color: COLORS.accent, cursor: "pointer", fontSize: 14, marginBottom: "1.5rem", padding: 0, fontFamily: "inherit" }}>← Back to Reviews</button>
        <div style={{ display: "grid", gridTemplateColumns: "1fr 2fr", gap: 16 }}>
          <Card style={{ textAlign: "center", padding: "2rem 1.25rem" }}>
            <div style={{ fontSize: 48, fontFamily: "'Space Grotesk', sans-serif", fontWeight: 800, color: gradeColor(emp.grade) }}>{emp.grade}</div>
            <div style={{ color: COLORS.text, fontWeight: 600, fontSize: 16, marginTop: 8 }}>{emp.employee}</div>
            <div style={{ color: COLORS.textMuted, fontSize: 13, marginTop: 4 }}>Annual Grade</div>
            <div style={{ marginTop: 20, display: "flex", flexDirection: "column", gap: 8 }}>
              {scores.map((s, i) => (
                <div key={i}>
                  <div style={{ display: "flex", justifyContent: "space-between", fontSize: 12, color: COLORS.textMuted, marginBottom: 4 }}>
                    <span>{quarters[i]}</span><span style={{ color: COLORS.text, fontWeight: 600 }}>{s}%</span>
                  </div>
                  <MiniBar val={s} color={gradeColor(emp.grade)} />
                </div>
              ))}
            </div>
          </Card>
          <div style={{ display: "grid", gap: 12 }}>
            <Card>
              <h3 style={{ color: COLORS.text, margin: "0 0 1rem", fontSize: 15, fontWeight: 600 }}>Quarterly Scores</h3>
              <div style={{ display: "grid", gridTemplateColumns: "repeat(4,1fr)", gap: 10 }}>
                {scores.map((s, i) => (
                  <div key={i} style={{ background: COLORS.bgCard2, borderRadius: 10, padding: "14px 12px", textAlign: "center" }}>
                    <div style={{ fontSize: 22, fontWeight: 700, color: gradeColor(emp.grade), fontFamily: "'Space Grotesk', sans-serif" }}>{s}</div>
                    <div style={{ fontSize: 11, color: COLORS.textMuted, marginTop: 4 }}>{quarters[i]}</div>
                  </div>
                ))}
              </div>
            </Card>
            <Card>
              <h3 style={{ color: COLORS.text, margin: "0 0 1rem", fontSize: 15, fontWeight: 600 }}>Competency Ratings</h3>
              {[["Technical Skills", 90], ["Communication", 85], ["Leadership", 78], ["Teamwork", 92], ["Initiative", 88]].map(([k, v]) => (
                <div key={k} style={{ marginBottom: 12 }}>
                  <div style={{ display: "flex", justifyContent: "space-between", fontSize: 13, marginBottom: 4 }}>
                    <span style={{ color: COLORS.text }}>{k}</span>
                    <span style={{ color: COLORS.textMuted }}>{v}%</span>
                  </div>
                  <MiniBar val={v} color={COLORS.accent} />
                </div>
              ))}
            </Card>
          </div>
        </div>
      </div>
    );
  }

  return (
    <div>
      <h1 style={{ fontFamily: "'Space Grotesk', sans-serif", fontWeight: 700, fontSize: 24, color: COLORS.text, margin: "0 0 1.5rem" }}>Performance Review</h1>
      <div style={{ display: "grid", gridTemplateColumns: "repeat(4, 1fr)", gap: 12, marginBottom: 16 }}>
        {[["Avg Score", "87.3%", COLORS.accent], ["Top Grade", "A+", COLORS.accent2], ["Reviews Done", "7/8", COLORS.warning], ["Improvement", "+4.2%", COLORS.success]].map(([l, v, c]) => (
          <Card key={l}>
            <div style={{ fontSize: 12, color: COLORS.textMuted }}>{l}</div>
            <div style={{ fontSize: 26, fontWeight: 700, color: c, fontFamily: "'Space Grotesk', sans-serif", marginTop: 6 }}>{v}</div>
          </Card>
        ))}
      </div>
      <Card>
        <h3 style={{ color: COLORS.text, fontWeight: 600, fontSize: 15, margin: "0 0 1rem" }}>Employee Performance Overview</h3>
        <div style={{ display: "grid", gridTemplateColumns: "repeat(4, 1fr)", gap: 12 }}>
          {PERFORMANCE_DATA.map((p, i) => (
            <div key={i} onClick={() => setSelected(p.employee)} style={{ background: COLORS.bgCard2, border: `1px solid ${COLORS.border}`, borderRadius: 12, padding: "1rem", cursor: "pointer" }}>
              <div style={{ display: "flex", justifyContent: "space-between", alignItems: "center", marginBottom: 12 }}>
                <Avatar initials={p.employee.split(" ").map(n => n[0]).join("").slice(0, 2)} size={36} index={i} />
                <div style={{ fontSize: 20, fontWeight: 800, color: gradeColor(p.grade), fontFamily: "'Space Grotesk', sans-serif" }}>{p.grade}</div>
              </div>
              <div style={{ fontSize: 13, fontWeight: 600, color: COLORS.text }}>{p.employee}</div>
              <div style={{ marginTop: 10 }}>
                <MiniBar val={p.q4} color={gradeColor(p.grade)} />
                <div style={{ fontSize: 11, color: COLORS.textMuted, marginTop: 4 }}>Q4: {p.q4}% · {p.trend === "up" ? "↑" : "→"} Trend</div>
              </div>
            </div>
          ))}
        </div>
      </Card>
    </div>
  );
}

// ── PROFILE ──
function ProfileEdit() {
  const [form, setForm] = useState({ name: "Admin User", email: "admin@nexus.io", phone: "+91 98000 00000", role: "Administrator", dept: "Management", location: "New Delhi", bio: "Managing the NexusHR platform for our 248-member organization." });
  const [saved, setSaved] = useState(false);

  const save = () => { setSaved(true); setTimeout(() => setSaved(false), 2500); };

  return (
    <div>
      <h1 style={{ fontFamily: "'Space Grotesk', sans-serif", fontWeight: 700, fontSize: 24, color: COLORS.text, margin: "0 0 1.5rem" }}>My Profile</h1>
      <div style={{ display: "grid", gridTemplateColumns: "280px 1fr", gap: 16 }}>
        <div style={{ display: "flex", flexDirection: "column", gap: 12 }}>
          <Card style={{ textAlign: "center", padding: "2rem 1.25rem" }}>
            <div style={{ display: "flex", justifyContent: "center", marginBottom: 16 }}>
              <Avatar initials="AU" size={80} index={0} />
            </div>
            <div style={{ fontFamily: "'Space Grotesk', sans-serif", fontWeight: 700, fontSize: 18, color: COLORS.text }}>{form.name}</div>
            <div style={{ fontSize: 13, color: COLORS.textMuted, marginTop: 4 }}>{form.role}</div>
            <div style={{ marginTop: 16 }}><StatusBadge status="active" /></div>
          </Card>
          <Card>
            <h3 style={{ color: COLORS.text, fontWeight: 600, fontSize: 14, margin: "0 0 1rem" }}>Leave Balance</h3>
            {[["Sick Leave", 8, 15, COLORS.danger], ["Annual Leave", 12, 20, COLORS.accent], ["Casual Leave", 3, 6, COLORS.warning]].map(([l, used, total, c]) => (
              <div key={l} style={{ marginBottom: 12 }}>
                <div style={{ display: "flex", justifyContent: "space-between", fontSize: 12, marginBottom: 4 }}>
                  <span style={{ color: COLORS.textMuted }}>{l}</span>
                  <span style={{ color: COLORS.text, fontWeight: 600 }}>{total - used} left</span>
                </div>
                <MiniBar val={total - used} max={total} color={c} />
              </div>
            ))}
          </Card>
        </div>
        <div style={{ display: "flex", flexDirection: "column", gap: 12 }}>
          <Card>
            <h3 style={{ color: COLORS.text, fontWeight: 600, fontSize: 15, margin: "0 0 1.25rem" }}>Personal Information</h3>
            <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr", gap: 14 }}>
              {[["Full Name", "name", "text"], ["Email", "email", "email"], ["Phone", "phone", "tel"], ["Role", "role", "text"], ["Department", "dept", "text"], ["Location", "location", "text"]].map(([l, k, t]) => (
                <div key={k}>
                  <label style={{ fontSize: 12, color: COLORS.textMuted, fontWeight: 500 }}>{l.toUpperCase()}</label>
                  <input type={t} value={form[k]} onChange={e => setForm(p => ({ ...p, [k]: e.target.value }))} style={{ width: "100%", marginTop: 6, background: COLORS.bgCard2, border: `1px solid ${COLORS.border}`, borderRadius: 10, padding: "10px 12px", color: COLORS.text, fontSize: 13, outline: "none", boxSizing: "border-box" }} />
                </div>
              ))}
              <div style={{ gridColumn: "span 2" }}>
                <label style={{ fontSize: 12, color: COLORS.textMuted, fontWeight: 500 }}>BIO</label>
                <textarea value={form.bio} onChange={e => setForm(p => ({ ...p, bio: e.target.value }))} rows={3} style={{ width: "100%", marginTop: 6, background: COLORS.bgCard2, border: `1px solid ${COLORS.border}`, borderRadius: 10, padding: "10px 12px", color: COLORS.text, fontSize: 13, resize: "none", outline: "none", boxSizing: "border-box" }} />
              </div>
            </div>
            <div style={{ display: "flex", gap: 10, marginTop: "1.25rem", alignItems: "center" }}>
              <button onClick={save} style={{ padding: "10px 24px", background: COLORS.accent, border: "none", borderRadius: 10, color: "#fff", fontSize: 14, fontWeight: 600, cursor: "pointer", fontFamily: "inherit" }}>Save Changes</button>
              {saved && <span style={{ color: COLORS.success, fontSize: 14, fontWeight: 500 }}>✓ Saved successfully!</span>}
            </div>
          </Card>
          <Card>
            <h3 style={{ color: COLORS.text, fontWeight: 600, fontSize: 15, margin: "0 0 1rem" }}>Security</h3>
            <div style={{ display: "grid", gridTemplateColumns: "1fr 1fr 1fr", gap: 12 }}>
              {["Current Password", "New Password", "Confirm Password"].map(l => (
                <div key={l}>
                  <label style={{ fontSize: 12, color: COLORS.textMuted, fontWeight: 500 }}>{l.toUpperCase()}</label>
                  <input type="password" placeholder="••••••••" style={{ width: "100%", marginTop: 6, background: COLORS.bgCard2, border: `1px solid ${COLORS.border}`, borderRadius: 10, padding: "10px 12px", color: COLORS.text, fontSize: 13, outline: "none", boxSizing: "border-box" }} />
                </div>
              ))}
            </div>
            <button style={{ marginTop: 14, padding: "9px 20px", background: `${COLORS.danger}20`, border: `1px solid ${COLORS.danger}30`, borderRadius: 10, color: COLORS.danger, fontSize: 13, fontWeight: 600, cursor: "pointer", fontFamily: "inherit" }}>Update Password</button>
          </Card>
        </div>
      </div>
    </div>
  );
}

// ── APP ROOT ──
export default function App() {
  const [user, setUser] = useState(null);
  const [page, setPage] = useState("dashboard");

  if (!user) return <LoginPage onLogin={setUser} />;

  const pages = {
    dashboard: <Dashboard />,
    employees: <EmployeeDirectory />,
    attendance: <AttendanceManagement />,
    leave: <LeaveManagement />,
    performance: <PerformanceReview />,
    profile: <ProfileEdit user={user} />,
  };

  return (
    <div style={{ display: "flex", height: "100vh", background: COLORS.bg, fontFamily: "'DM Sans', sans-serif", color: COLORS.text, overflow: "hidden" }}>
      <style>{`
        @import url('https://fonts.googleapis.com/css2?family=DM+Sans:wght@300;400;500;600;700&family=Space+Grotesk:wght@400;500;600;700&display=swap');
        * { box-sizing: border-box; margin: 0; padding: 0; }
        body { background: #0A0A0F; }
        input, select, textarea { color-scheme: dark; font-family: 'DM Sans', sans-serif; }
        button { font-family: 'DM Sans', sans-serif; }
        ::-webkit-scrollbar { width: 4px; }
        ::-webkit-scrollbar-track { background: #111118; }
        ::-webkit-scrollbar-thumb { background: #2a2a3a; border-radius: 4px; }
      `}</style>
      <Sidebar active={page} setActive={setPage} user={user} onLogout={() => { setUser(null); setPage("dashboard"); }} />
      <main style={{ flex: 1, overflowY: "auto", padding: "2rem" }}>
        {pages[page]}
      </main>
    </div>
  );
}

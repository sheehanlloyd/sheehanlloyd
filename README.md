<h1 align="center">Sheehan Lloyd</h1>

<p align="center">
  Incoming Software Engineering Intern @ Apple, Languages &amp; Runtimes (Swift Tooling &amp; Build), Winter 2027<br>
  Software Engineering @ University of Waterloo
</p>

<p align="center">
  <a href="https://sheehanlloyd.com"><img src="https://img.shields.io/badge/WEBSITE-000000?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Website"></a>
  <a href="https://www.linkedin.com/in/sheehanlloyd/"><img src="https://img.shields.io/badge/LINKEDIN-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://sheehanlloyd.com/wp-content/uploads/2026/01/Sheehan_Lloyd-4.pdf"><img src="https://img.shields.io/badge/RESUME-E34F26?style=for-the-badge&logoColor=white" alt="Resume"></a>
  <a href="mailto:sheehan.lloyd@gmail.com"><img src="https://img.shields.io/badge/EMAIL-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
</p>

I wrote a debugger that runs programs backwards, so here is my timeline the same way:

```
$ chronos replay sheehan
[next] SWE intern @ Apple · Languages & Runtimes · Swift Tooling & Build · Winter 2027
(chronos) reverse-continue
[prev] SWE intern, agentic AI @ Redcan.ai
(chronos) reverse-continue
[base] Software Engineering @ University of Waterloo
(chronos) print interests
compilers and debuggers · developer tools · distributed systems
```

---

## Projects

<table>
<tr><td>

### [Chronos](https://github.com/sheehanlloyd/chronos) &nbsp; <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">

**A reverse-execution debugger for AArch64 Linux.** It records a C program by single-stepping it under `ptrace`, keeps a checkpoint every 64 instructions, and goes backwards by restoring a checkpoint and replaying to the step you asked for. Reverse-step, reverse-continue to a breakpoint, or drag a timeline in the web UI.

<a href="https://github.com/sheehanlloyd/chronos"><img src="https://raw.githubusercontent.com/sheehanlloyd/chronos/master/docs/img/live-reverse-demo.gif" width="720" alt="Chronos web UI: a breakpoint, two reverse continues and a drag on the execution timeline"></a>

Built from raw `ptrace` up: software breakpoints, DWARF line and type parsing, checkpoints by injecting `clone` into the target. Every replayed step is compared against the recording in CI on an arm64 runner.

<sub>[How replay works](https://github.com/sheehanlloyd/chronos/blob/master/docs/REPLAY.md) · [What the tests check](https://github.com/sheehanlloyd/chronos/blob/master/docs/TESTING.md)</sub>

</td></tr>
<tr><td>

### [Patchbeam](https://github.com/sheehanlloyd/Patchbeam) &nbsp; <img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift">

**A native Mac app that lives in the notch and turns a failing test into a checked patch.** Paste a traceback; it runs your coding agent in a separate Git worktree, runs your own check command, and shows the real exit code and diff. Nothing touches your branch until you click Apply.

<a href="https://github.com/sheehanlloyd/Patchbeam"><img src="https://raw.githubusercontent.com/sheehanlloyd/Patchbeam/main/docs/media/hero.gif" width="720" alt="Patchbeam: a failing Python test, an agent editing in a separate worktree, the check going from exit 1 to exit 0"></a>

</td></tr>
<tr><td>

### [Onyx](https://github.com/sheehanlloyd/Onyx) &nbsp; <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">

**A local-first AI code editor for macOS, where models run on your own Mac.** A fork of Code - OSS with an agent added. What the model writes is a proposal drawn in pencil beside your code, and it only becomes ink when you accept it; every shell command asks first. The evaluation was registered before the data existed, and the results that went badly are published next to the ones that went well.

</td></tr>
<tr><td>

### [EdgeMesh](https://github.com/sheehanlloyd/EdgeMesh) &nbsp; <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">

**A distributed edge proxy and cache with a Raft control plane written from the paper.** Configuration gets strong consistency, cached content gets eventual consistency, and the data plane keeps serving when the control plane is down. Consistent-hash peer caching, OpenTelemetry, Kubernetes, and reproducible chaos tests.

</td></tr>
<tr><td>

### [Reachset](https://github.com/sheehanlloyd/reachset) &nbsp; <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">

**What can this service account actually reach?** Ingests identities, credentials and grants from SaaS apps into one Postgres schema and computes, for every non-human identity, the resources it can reach and the delegation chain that gets it there. Blast radius, what-if revoke and least-privilege analyses on top.

</td></tr>
</table>

<sub>Also: [WHOOP Second Wind](https://github.com/sheehanlloyd/whoop-secondwind), an MCP server for WHOOP recovery and calendar data · [Trunk](https://github.com/sheehanlloyd/trunk), an AI receptionist for trades businesses</sub>

---

## Toolbox

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white" alt="Java">
  <img src="https://img.shields.io/badge/C-A8B9CC?style=flat-square&logo=c&logoColor=black" alt="C">
  <img src="https://img.shields.io/badge/C++-00599C?style=flat-square&logo=cplusplus&logoColor=white" alt="C++">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP">
  <img src="https://img.shields.io/badge/SQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="SQL">
  <img src="https://img.shields.io/badge/Lua-2C2D72?style=flat-square&logo=lua&logoColor=white" alt="Lua">
  <img src="https://img.shields.io/badge/Rust-000000?style=flat-square&logo=rust&logoColor=white" alt="Rust">
  <img src="https://img.shields.io/badge/Swift-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift">
  <img src="https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white" alt="Go">
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS">
  <img src="https://img.shields.io/badge/Arduino-00979D?style=flat-square&logo=arduino&logoColor=white" alt="Arduino">
</p>

<p>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" alt="PostgreSQL">
  <img src="https://img.shields.io/badge/SQL%20Server-CC2927?style=flat-square&logo=microsoftsqlserver&logoColor=white" alt="SQL Server">
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite">
  <img src="https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white" alt="PyTorch">
  <img src="https://img.shields.io/badge/JAX-D04FF3?style=flat-square&logo=google&logoColor=white" alt="JAX">
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" alt="NumPy">
  <img src="https://img.shields.io/badge/SciPy-8CAAE6?style=flat-square&logo=scipy&logoColor=white" alt="SciPy">
</p>

<p>
  <img src="https://img.shields.io/badge/Linux-FCC624?style=flat-square&logo=linux&logoColor=black" alt="Linux">
  <img src="https://img.shields.io/badge/Debian-A81D33?style=flat-square&logo=debian&logoColor=white" alt="Debian">
  <img src="https://img.shields.io/badge/Ubuntu-E95420?style=flat-square&logo=ubuntu&logoColor=white" alt="Ubuntu">
  <img src="https://img.shields.io/badge/AWS-FF9900?style=flat-square&logo=amazonwebservices&logoColor=white" alt="AWS">
  <img src="https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white" alt="Azure">
  <img src="https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white" alt="Docker">
  <img src="https://img.shields.io/badge/CI%2FCD-2088FF?style=flat-square&logo=githubactions&logoColor=white" alt="CI/CD">
  <img src="https://img.shields.io/badge/Bash-4EAA25?style=flat-square&logo=gnubash&logoColor=white" alt="Bash">
  <img src="https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white" alt="Git">
  <img src="https://img.shields.io/badge/Emacs-7F5AB6?style=flat-square&logo=gnuemacs&logoColor=white" alt="Emacs">
  <img src="https://img.shields.io/badge/Vim-019733?style=flat-square&logo=vim&logoColor=white" alt="Vim">
</p>

---

## Certifications

<table width="100%">
  <tr>
    <td align="center" width="16.6%">
      <img src="https://img.shields.io/badge/AWS-FF9900?style=for-the-badge&logo=amazonwebservices&logoColor=white" alt="AWS"><br>
      <b>Solutions Architect</b><br>
      <sub>Associate · Jan 2026</sub>
    </td>
    <td align="center" width="16.6%">
      <img src="https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Azure"><br>
      <b>Data Scientist</b><br>
      <sub>Associate · Jan 2026</sub>
    </td>
    <td align="center" width="16.6%">
      <img src="https://img.shields.io/badge/CompTIA-C8202F?style=for-the-badge&logo=comptia&logoColor=white" alt="CompTIA"><br>
      <b>Linux+</b><br>
      <sub>Jul 2025</sub>
    </td>
    <td align="center" width="16.6%">
      <img src="https://img.shields.io/badge/Oracle-F80000?style=for-the-badge&logo=oracle&logoColor=white" alt="Oracle"><br>
      <b>Java SE 8 Programmer I</b><br>
      <sub>Jan 2025</sub>
    </td>
    <td align="center" width="16.6%">
      <img src="https://img.shields.io/badge/Azure-0078D4?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="Azure"><br>
      <b>AI Engineer</b><br>
      <sub>Associate · Jul 2024</sub>
    </td>
    <td align="center" width="16.6%">
      <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python Institute"><br>
      <b>PCAP</b><br>
      <sub>Associate Python · Jul 2024</sub>
    </td>
  </tr>
</table>

<p align="center"><sub>Also: Fortinet NSE 1–3 · Azure AI Fundamentals · PCEP Entry-Level Python</sub></p>

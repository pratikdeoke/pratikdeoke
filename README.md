<div align="center">

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=26&duration=3000&pause=1000&color=3B82F6&center=true&vCenter=true&width=600&lines=Hi+%F0%9F%91%8B%2C+I'm+Pratik;Final+Year+CSE+Student;Backend+%7C+Cloud+%7C+Scalable+Systems" alt="Typing SVG" />

<p>
  <img src="https://img.shields.io/badge/Final_Year-CSE_Student-3B82F6?style=for-the-badge" alt="Final Year CSE Student" />
  <img src="https://img.shields.io/badge/Ex--SWE_Intern-EVArc-10B981?style=for-the-badge" alt="Ex SWE Intern at EVArc" />
</p>

<p><i>Building scalable systems, reliable backend services, and production-ready applications.</i></p>

<p>
  <a href="https://www.linkedin.com/in/pratikdeoke"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:deokepratik3@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</p>

</div>

---

## 👨‍💻 About Me

I'm a final-year Computer Science Engineering student with hands-on experience building secure, reliable backend services in cloud-native, microservice-based environments. I enjoy designing scalable systems and turning complex workflows into production-ready applications.

---

## 💼 Experience

<table>
  <tr>
    <td>
      <h3>🚀 EVArc — SWE Intern</h3>
      <p>📍 Remote &nbsp;|&nbsp; 🗓 August 2025 – September 2025</p>
      <ul>
        <li>Built backend features for <b>Wallet Services</b> using <b>Java, MongoDB, and AWS Lambda</b>, focusing on secure and reliable payment pipelines.</li>
        <li>Implemented <b>Ledger & Reconciliation</b> pipelines to ensure transaction accuracy, consistency, and automated reconciliation.</li>
        <li>Collaborated in a <b>6-member team</b> across distributed microservices, delivering end-to-end transaction workflows in a cloud-native architecture.</li>
      </ul>
    </td>
  </tr>
</table>

---

## 🌍 Open Source Contributions

<table>
<tr>
<td width="100%" valign="top">

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12,20,24&height=90&section=header&text=Compiler%20Explorer&fontSize=34&fontColor=ffffff&animation=twinkling&fontAlignY=50" alt="Compiler Explorer" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3000&pause=1200&color=3B82F6&center=true&vCenter=true&width=620&lines=feat(gccdump):+Library+Functions+toggle;Resolves+issue+%239118+in+GCC+dump+pane;TypeScript+%7C+Full-stack+wiring+%7C+Regression+tests" alt="Typing animation" />

<p>
  <a href="https://github.com/compiler-explorer/compiler-explorer/pull/9137"><img src="https://img.shields.io/badge/Pull_Request-%239137-3B82F6?style=for-the-badge&logo=github&logoColor=white" alt="Pull Request 9137" /></a>
  <img src="https://img.shields.io/github/issues/detail/state/compiler-explorer/compiler-explorer/9137?style=for-the-badge&label=Status" alt="PR status" />
  <a href="https://github.com/compiler-explorer/compiler-explorer/issues/9118"><img src="https://img.shields.io/badge/Fixes-%239118-10B981?style=for-the-badge&logo=github&logoColor=white" alt="Fixes 9118" /></a>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
</p>

</div>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🐞 The Problem</h3>
      <p>The GCC dump pane silently deleted every function whose source path contained <code>/usr/</code>, <code>/opt/</code>, or <code>/include/</code>, making inlined standard-library and third-party functions impossible to inspect.</p>
    </td>
    <td width="50%" valign="top">
      <h3>💡 The Solution</h3>
      <p>An opt-in <b>Library Functions</b> toggle in the Options dropdown. The filter stays on by default, so existing behavior is unchanged.</p>
    </td>
  </tr>
</table>

### 🔌 End-to-End Wiring

```mermaid
flowchart LR
    A[Options Toggle] --> B[GccDumpFiltersState]
    B --> C[compiler.ts]
    C --> D[GccDumpOptions]
    D --> E[processGccDumpOutput]
    E --> F[trimGccDumpHeaderFunctions]
```

### ✅ Quality Checks

<p>
  <img src="https://img.shields.io/badge/Regression_Test-Added-10B981?style=flat-square&logo=checkmarx&logoColor=white" alt="Regression test added" />
  <img src="https://img.shields.io/badge/Existing_Unit_Tests-24_Passing-10B981?style=flat-square" alt="24 unit tests passing" />
  <img src="https://img.shields.io/badge/tsc_--noEmit-Clean-3B82F6?style=flat-square&logo=typescript&logoColor=white" alt="tsc clean" />
  <img src="https://img.shields.io/badge/Manually_Verified-GCC_Tree%2FRTL_Viewer-8B5CF6?style=flat-square" alt="Manually verified" />
</p>

<div align="right">
  <a href="https://github.com/compiler-explorer/compiler-explorer/pull/9137"><b>View the Pull Request →</b></a>
</div>

</td>
</tr>
</table>

<br/>



### 🛡️ Envoy — Thrift Compact Protocol Overflow Fix

<table>
<tr>
<td width="100%" valign="top">

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=rect&color=gradient&customColorList=12,20,24&height=90&section=header&text=Envoy%20Proxy&fontSize=34&fontColor=ffffff&animation=twinkling&fontAlignY=50" alt="Envoy" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=18&duration=3000&pause=1200&color=3B82F6&center=true&vCenter=true&width=700&lines=thrift%3A+fix+signed+integer+overflow;uint64_t-safe+Compact+Protocol+length+checks;INT32_MAX+edge-case+regression+coverage" alt="Typing animation" />

<p>
  <a href="https://github.com/envoyproxy/envoy/pull/47764">
    <img src="https://img.shields.io/badge/Pull_Request-%2347764-3B82F6?style=for-the-badge&logo=github&logoColor=white" alt="Pull Request 47764" />
  </a>
  <img src="https://img.shields.io/badge/Status-Merged_into_main-10B981?style=for-the-badge&logo=github&logoColor=white" alt="Merged into main" />
  <img src="https://img.shields.io/badge/C%2B%2B-00599C?style=for-the-badge&logo=cplusplus&logoColor=white" alt="C++" />
  <img src="https://img.shields.io/badge/Thrift-Protocol_Fix-8B5CF6?style=for-the-badge" alt="Thrift Protocol" />
</p>

</div>

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🐞 The Problem</h3>
      <p>
        Thrift Compact Protocol performed buffer-length calculations using signed <code>int32_t</code> arithmetic before casting the result to <code>uint64_t</code>. Decoded lengths near <code>INT32_MAX</code> could trigger signed integer overflow, resulting in undefined behavior during buffer-availability checks.
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>💡 The Solution</h3>
      <p>
        Fixed both <code>readMessageBegin()</code> and <code>readString()</code> by widening individual operands to <b><code>uint64_t</code> before addition</b>, ensuring length calculations execute in the unsigned 64-bit domain.
      </p>
    </td>
  </tr>
</table>

### 🔧 Implementation & Regression Coverage

```mermaid
flowchart LR
    A[Decoded Varint Length] --> B[Promote Operands to uint64_t]
    B --> C[Unsigned 64-bit Addition]
    C --> D[Buffer Availability Check]
    D --> E[Reject Incomplete Input]
```

### ✅ Quality Checks

<p>
  <img src="https://img.shields.io/badge/Regression_Cases-Added-10B981?style=flat-square&logo=checkmarx&logoColor=white" alt="Regression cases added" />
  <img src="https://img.shields.io/badge/INT32_MAX-Edge_Cases_Covered-3B82F6?style=flat-square" alt="INT32_MAX edge cases covered" />
  <img src="https://img.shields.io/badge/Parser_State-Preservation_Verified-8B5CF6?style=flat-square" alt="Parser state preservation verified" />
  <img src="https://img.shields.io/badge/Merged-December_3%2C_2026-10B981?style=flat-square&logo=github" alt="Merged December 3 2026" />
</p>

<div align="right">
  <a href="https://github.com/envoyproxy/envoy/pull/47764/changes"><b>View the Implementation & Diff →</b></a>
</div>

</td>
</tr>
</table>

---

### Engineering Breakdown

| Dimension | Details |
|:--|:--|
| **Component** | Thrift Compact Protocol |
| **Affected paths** | `readMessageBegin()` · `readString()` |
| **Root cause** | Signed integer addition before conversion to `uint64_t` |
| **Resolution** | Widened operands individually before arithmetic |
| **Language** | C++ |
| **Regression coverage** | `INT32_MAX` boundary-condition tests |

### The Technical Challenge

The original buffer-availability checks performed signed integer addition before casting the final result to `uint64_t`.

When decoded varint lengths approached `INT32_MAX`, intermediate arithmetic could overflow, invoking undefined behavior in C++.

### The Engineering Fix

Changed the arithmetic to perform operations in the unsigned 64-bit domain from the beginning.

```cpp
// Before: signed addition occurs before widening
static_cast<uint64_t>(a + b);

// After: widen operands before addition
static_cast<uint64_t>(a) +
    static_cast<uint64_t>(b);
```

Applied the correction to both parsing paths:

- `readMessageBegin()` — widened `id_size`, `name_len_size`, and `name_len`.
- `readString()` — widened `str_len` and `len_size`.

### Regression Testing & Verification

Added targeted regression tests using `INT32_MAX` encoded as a five-byte varint.

| Test scenario | Expected behavior |
|:--|:--|
| Large message-name length | Return `false` for insufficient buffer |
| Large string length | Return `false` for insufficient buffer |
| Signed overflow detection | Previously reproducible under UBSan |

<p>
  <img src="https://img.shields.io/badge/Regression_Tests-Added-238636?style=flat-square" />
  <img src="https://img.shields.io/badge/UBSan-Overflow_Reproduction-7C3AED?style=flat-square" />
  <img src="https://img.shields.io/badge/CI-18_Checks_Passed-238636?style=flat-square" />
</p>

---

<p align="right">
  <b>
    <a href="https://github.com/envoyproxy/envoy/pull/47764">PULL REQUEST ↗</a>
    &nbsp; · &nbsp;
    <a href="https://github.com/envoyproxy/envoy/pull/47764/changes">SOURCE DIFF ↗</a>
  </b>
</p>

---

## 🛠 Tech Stack

<table>
  <tr>
    <td width="220"><b>👨‍💻 Programming Languages</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=java,cpp,py,js" alt="Languages" />
    </td>
  </tr>
  <tr>
    <td><b>🌐 Web Technologies</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=react,html,css,nodejs,express" alt="Web" />
    </td>
  </tr>
  <tr>
    <td><b>🗄️ Databases</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=postgres,mongodb,redis,mysql" alt="Databases" /><br />
    </td>
  </tr>
  <tr>
    <td><b>🧰 Tools & Platforms</b></td>
    <td>
      <img src="https://skillicons.dev/icons?i=git,github,docker,kafka,aws,vercel,postman,cmake" alt="Tools" />
    </td>
  </tr>
  <tr>
    <td><b>🤖 AI/ML & GenAI</b></td>
    <td>
      <img src="https://img.shields.io/badge/RAG-8B5CF6?style=for-the-badge" alt="TensorFlow" />
      <img src="https://img.shields.io/badge/RAG-8B5CF6?style=for-the-badge" alt="RAG" />
      <img src="https://img.shields.io/badge/Embeddings-8B5CF6?style=for-the-badge" alt="Embeddings" />
      <img src="https://img.shields.io/badge/Sentence_Transformers-8B5CF6?style=for-the-badge" alt="Sentence Transformers" />
      <img src="https://img.shields.io/badge/pgvector-8B5CF6?style=for-the-badge" alt="pgvector" />
      <img src="https://img.shields.io/badge/LLM_APIs-8B5CF6?style=for-the-badge" alt="LLM APIs" />
    </td>
  </tr>
  <tr>
    <td><b>📚 Fundamentals</b></td>
    <td>
      <img src="https://img.shields.io/badge/DBMS-10B981?style=for-the-badge" alt="DBMS" />
      <img src="https://img.shields.io/badge/DSA-10B981?style=for-the-badge" alt="DSA" />
      <img src="https://img.shields.io/badge/OOP-10B981?style=for-the-badge" alt="OOP" />
      <img src="https://img.shields.io/badge/Operating_Systems-10B981?style=for-the-badge" alt="Operating Systems" />
      <img src="https://img.shields.io/badge/System_Design-10B981?style=for-the-badge" alt="System Design" />
      <img src="https://img.shields.io/badge/Computer_Networks-10B981?style=for-the-badge" alt="Computer Networks" />
    </td>
  </tr>
</table>

---

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=100&section=header&animation=fadeIn" alt="" width="100%" />

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=16&duration=2500&pause=1000&color=3B82F6&center=true&vCenter=true&width=500&lines=Every+commit+counts;Consistency+over+intensity;Building+in+public" alt="Typing animation" />

<br />

<img src="./profile-3d-contrib/profile-night-green.svg" alt="3D contribution graph" width="100%" />
<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=12,20,24&height=100&section=footer&reversal=true" alt="" width="100%" />

</div>

---

## 📊 GitHub Stats

<div align="center">
  <img height="170" src="https://github-readme-stats.vercel.app/api?username=pratikdeoke&show_icons=true&theme=transparent&hide_border=true&title_color=3B82F6&icon_color=3B82F6&text_color=8B949E" alt="GitHub Stats" />
  <img height="170" src="https://github-readme-stats.vercel.app/api/top-langs/?username=pratikdeoke&layout=donut&langs_count=8&custom_title=Languages&bg_color=0D1117&border_color=30363D&title_color=58A6FF&text_color=FFFFFF&border_radius=10" alt="Languages" />
  <br />
  <img src="https://streak-stats.demolab.com?user=pratikdeoke&theme=transparent&hide_border=true&ring=3B82F6&fire=3B82F6&currStreakLabel=8B949E&sideLabels=8B949E&currStreakNum=8B949E&sideNums=8B949E&dates=8B949E" alt="GitHub Streak" />
</div>

---

## 📫 Let's Connect

<div align="center">
  <a href="https://www.linkedin.com/in/pratikdeoke"><img src="https://skillicons.dev/icons?i=linkedin" alt="LinkedIn" /></a>
  &nbsp;
  <a href="mailto:deokepratik3@gmail.com"><img src="https://skillicons.dev/icons?i=gmail" alt="Gmail" /></a>
  <br /><br />
  <i>Open to opportunities, collaborations, and conversations about backend and cloud engineering.</i>
  <br /><br />
  ⭐ <b>Thanks for stopping by!</b> ⭐
</div>

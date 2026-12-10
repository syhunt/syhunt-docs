# Engine Modes

## Overview

Syhunt 7.3 marks a major milestone in the evolution of the product. It is the first release to introduce locally running AI-powered scan engines alongside the classic deterministic engine, offering new scanning modes: Symbiotic AI, Deep AI Audit, Pure AI, and Augmented. Together, these innovations define the next generation of Syhunt Hybrid: Syhunt Hybrid NX.

Each engine mode activates a specific combination of analysis engines, offering different levels of analysis depth, computational requirements, and AI-assisted vulnerability detection.

All AI-powered analysis is performed locally, on-device, without requiring external AI services or transmitting application source code to third-party AI providers.

While the classic Deterministic mode remains available to existing users, the new AI-powered engine modes are exclusive to Syhunt Hybrid NX and require a paid license migration for existing license holders. This reflects the extraordinary amount of research, engineering, model training and optimization, computational resources, and development time invested in creating these capabilities, as well as the ongoing investment required to refine and expand them in future releases. See [Licensing and Availability](#licensing-and-availability) for further details.

### Responsible AI and Community Availability

In the past, Syhunt offered Syhunt Community, a feature-limited edition of its application security testing software. Syhunt is currently evaluating the possibility of introducing a new Community edition based on its next-generation NX technology.

However, a key consideration in this process is the responsible development and distribution of AI-powered security technologies. The ability of Syhunt Hybrid NX to discover vulnerabilities in application source code at scale using artificial intelligence raises significant concerns regarding its potential misuse, particularly given that our AI models have been specifically trained and highly optimized for vulnerability discovery and are designed to run entirely on-device using readily available consumer-grade GPU hardware.

As a result, access to Syhunt Hybrid NX is currently restricted to corporations and government agencies, subject to a prior background review and organizational approval process.

Syhunt remains committed to supporting the wider cybersecurity community while ensuring that its advanced AI-powered vulnerability discovery capabilities are made available in a responsible manner. The potential introduction of an NX-based Community edition will depend on the outcome of this ongoing evaluation.

## Engine Mode Comparison

The following table illustrates which analysis engines are activated by each engine mode during static application security testing (SAST).

| Analysis Engine | Symbiotic AI | Deep AI Audit | Pure AI | Augmented | Deterministic |
|---|---|---|---|---|---|
| Deterministic Engine (Rule-Based) | Yes | Yes | — | Yes | Yes |
| Symbiotic AI Engine | Full | Full | Full | Confidence Score Only | — |
| Deep AI Audit Engine (Sastria) | — | Yes | Yes | — | — |
| Deep AI Audit Engine (SastriaTwin) | — | Yes | Yes | — | — |
| Secrets AI Engine | Full | Full | Full | FP Reduction Only | — |
| Jet AI Engine (planned) | Planned | Planned | Planned | Planned | — |
| **Active Engines** | **3** | **5** | **4** | **3** | **1** |
| **Planned Engine Count (including JET-AI)** | **4** | **6** | **5** | **4** | **1** |
| **GPU Required** | **No** | **Yes** | **Yes** | **No** | **No** |
| **CLI Identifier** | `symb` | `deep` | `pure` | `aug` | `det` |

FP Reduction refers to False Positive Reduction. JET-AI is currently under development, with full integration expected in early 2027. JET-AI is not yet integrated into Syhunt; its inclusion in the table reflects the planned engine composition. A dash indicates that the engine is not activated in the selected mode.

## Scanner Compatibility

The availability of engine modes depends on the type of security analysis being performed. Static analysis (SAST) and mobile analysis (MAST) support all five engine modes, dynamic analysis (DAST) supports three, and API scanning (AAST) supports two.

| Engine Mode | Static Analysis (SAST) | Mobile Analysis (MAST) | Dynamic Analysis (DAST) | API Scan (AAST) | GPU Required |
|---|---|---|---|---|---|
| Symbiotic AI | Yes | Yes | Yes | No | No |
| Deep AI Audit | Yes | Yes | No | No | Yes |
| Pure AI | Yes | Yes | No | No | Yes |
| Augmented | Yes | Yes | Yes | Yes | No |
| Deterministic | Yes | Yes | Yes | Yes | No |

Deep AI Audit and Pure AI are currently exclusive to static and mobile analysis. All engine modes available for dynamic analysis and API scanning can operate without requiring a GPU.

## Analysis Engines and Coverage

Syhunt Hybrid NX integrates multiple analysis technologies, each with its own vulnerability coverage, programming language support, framework coverage, and computational requirements. The coverage figures below relate to source code analysis.

### Deterministic Engine

Syhunt's classic rule-based analysis engine, developed and continuously refined over successive product generations.

- 49 vulnerability categories.
- Limited secrets detection support.
- 18 programming languages.
- 29 frameworks.
- No GPU required.

The Deterministic Engine provides the foundation for traditional security analysis and remains available independently of the new AI-powered engines.

### Symbiotic AI Engine

Syhunt's Symbiotic AI Engine integrates deterministic analysis and artificial intelligence into a unified analysis system.

The initial release focuses on five key vulnerability categories:

- Cross-Site Scripting (XSS), including DOM-based XSS.
- SQL Injection.
- Command Injection.
- Remote File Inclusion (RFI) and Local File Inclusion (LFI).
- Exposure of Secrets.

The engine initially focuses on PHP, JavaScript, Python, and Java, while also providing language-agnostic analysis capabilities. Specialized support for 20 programming languages is planned, along with further expansion of vulnerability coverage.

The engine covers over 60 frameworks and can operate on standard CPUs without requiring a GPU. GPU acceleration can further improve its performance.

#### Language-Agnostic Analysis

In addition to its specialized programming language support, the Symbiotic AI Engine provides language-agnostic analysis capabilities, allowing it to identify potential security vulnerabilities in source code written in other programming languages.

By default, language-agnostic analysis operates in a more restricted manner across all hunt methods to minimize false positives and maintain the quality and reliability of scan results.

The **Complete Paranoid** hunt method is an exception, enabling the experimental full language-agnostic mode of the Symbiotic AI Engine. This allows the engine to perform broader security analysis of source code regardless of the programming language used.

When combined with an engine mode that activates the full capabilities of the Symbiotic AI Engine, the Complete Paranoid hunt method can therefore be used to analyze applications written in programming languages not yet officially supported by Syhunt.

As this capability is experimental, vulnerability detection accuracy may vary and the analysis may produce a higher number of false positives, particularly when scanning source code written in unsupported programming languages.

### Sastria AI Engines

The Sastria AI engines, including Sastria and SastriaTwin, use advanced, locally running AI reasoning models specialized in application security analysis. These engines provide the deep analysis capabilities available through the Deep AI Audit and Pure AI engine modes.

Their coverage includes:

- OWASP Top 10.
- OWASP API Security Top 10.
- OWASP Mobile Top 10.
- 42 vulnerability categories, including secrets.
- Specialization in 20 programming languages, alongside language-agnostic analysis capabilities.
- Over 50 frameworks.

Supported GPU hardware is required to activate these engines.

#### Parallel Analysis Architecture

The Sastria AI engines operate in parallel with the other analysis workflow, rather than waiting for its completion.

In Deep AI Audit mode, the Sastria AI engines run concurrently with the combined Deterministic, Symbiotic AI, and Secrets AI analysis workflow. The Deterministic Engine and Symbiotic AI Engine are not separate parallel workflows. The Secrets AI Engine operates together with the Symbiotic AI Engine.

In Pure AI mode, the Sastria AI engines run concurrently with the combined Symbiotic AI and Secrets AI analysis workflow, without activating the standalone Deterministic Engine.

This architecture enables independent AI reasoning to take place alongside the other analysis technologies, without introducing a sequential dependency between the two analysis workflows.

**Deep AI Audit — simplified architecture:**

```mermaid
flowchart TD
    A[Source Code] --> B[Deterministic, Symbiotic AI and Secrets AI workflow]
    A --> C[Sastria AI Engines]
    B --> D[Security Scan Results]
    C --> D
```

**Pure AI — simplified architecture:**

```mermaid
flowchart TD
    A[Source Code] --> B[Symbiotic AI and Secrets AI workflow]
    A --> C[Sastria AI Engines]
    B --> D[Security Scan Results]
    C --> D
```

The diagrams show Secrets AI as part of the Symbiotic AI workflow and do not specify the internal execution order of the combined workflow. JET-AI is not shown because it has not yet been integrated.

#### Language-Agnostic Analysis

Unlike the Symbiotic AI Engine, the Sastria AI engines operate at their full analysis capabilities across all hunt methods, including their language-agnostic analysis capabilities.

Although these engines are specialized in 20 programming languages, their analysis is not limited to those languages. They can also analyze source code written in programming languages not yet officially supported by Syhunt.

Selecting the Complete Paranoid hunt method is not required to enable full language-agnostic analysis when using the Sastria AI engines. Their full capabilities are available whenever the Deep AI Audit or Pure AI engine mode is selected, regardless of the hunt method.

### Jet AI Engine (JET-AI)

JET-AI is a lightweight AI model designed to enhance Syhunt’s security analysis through fast AI-assisted decision-making.

JET-AI is still under active development and has not yet been integrated into Syhunt. Full integration into Syhunt is expected in early 2027. The model is already included in the ISO-based model distribution, so users who have installed the corresponding model package will not need to download the JET-AI model separately when integration becomes available.

### Analysis Engine Coverage Comparison

| Capability | Deterministic | Symbiotic AI | Sastria AI |
|---|---|---|---|
| Analysis technology | Rule-based | Integrated deterministic and AI | Advanced AI reasoning |
| Vulnerability categories | 49 | 5 initially | 42 |
| Secrets detection | Limited | Supported | Supported |
| Programming languages | 18 | 4 initially, 20 planned | 20 specialized |
| Language-agnostic AI analysis | — | Yes | Yes |
| Frameworks | 29 | 60+ | 50+ |
| GPU required | No | No | Yes |
| GPU acceleration | — | Supported | Required |
| External AI services required | No | No | No |

The coverage of individual engines is complementary and may overlap. Vulnerability category, programming language, and framework counts should not be added together to calculate the overall coverage of an engine mode.

### Language-Agnostic Analysis Comparison

| Capability | Symbiotic AI Engine | Sastria AI Engines |
|---|---|---|
| Hunt methods other than Complete Paranoid | Restricted to minimize false positives | Full |
| Complete Paranoid hunt method | Experimental full mode | Full |
| Analysis of unsupported programming languages | Full mode recommended | Supported across all hunt methods |
| GPU required | No | Yes |

Engine modes determine which analysis engines are activated, while hunt methods determine the scope and aggressiveness of the security assessment. The Symbiotic AI behavior described above applies to engine modes that activate its full analysis capabilities, rather than confidence scoring alone.

## Available Engine Modes

### Symbiotic AI

Combines traditional deterministic analysis with Syhunt's Symbiotic AI technology, in which deterministic analysis and artificial intelligence operate together as an integrated system.

This mode is designed to provide a balance between analysis depth, performance, and hardware requirements. It activates the full capabilities of both the Symbiotic AI and Secrets AI engines, alongside the Deterministic Engine during static analysis.

**Active engines in SAST (3):**

- Deterministic Engine (Rule-Based)
- Symbiotic AI Engine (Full)
- Secrets AI Engine (Full)

**Planned addition:** Jet AI Engine (not yet integrated).

**Availability:** SAST, DAST and MAST.  
**GPU required:** No.  
**CLI identifier:** `symb`

### Deep AI Audit

The most comprehensive engine mode in Syhunt Hybrid NX. It combines all five currently available analysis engines, including traditional deterministic analysis, Symbiotic AI, and the advanced AI reasoning models Sastria and SastriaTwin, to perform deeper security analysis.

The Sastria AI engines operate in parallel with the combined Deterministic, Symbiotic AI, and Secrets AI analysis workflow. This mode is designed for comprehensive security assessments that benefit from complementary deterministic and AI-powered analysis technologies.

**Active engines (5):**

- Deterministic Engine (Rule-Based)
- Symbiotic AI Engine (Full)
- Deep AI Audit Engine (Sastria)
- Deep AI Audit Engine (SastriaTwin)
- Secrets AI Engine (Full)

**Planned addition:** Jet AI Engine (not yet integrated).

**Availability:** SAST and MAST.  
**GPU required:** Yes.  
**CLI identifier:** `deep`

### Pure AI

Performs AI-native security analysis without activating Syhunt's standalone classic deterministic engine.

This mode activates all four currently available AI-powered analysis engines, including the full capabilities of the Symbiotic AI and Secrets AI engines, as well as the advanced AI reasoning capabilities of Sastria and SastriaTwin. The Sastria AI engines operate in parallel with the combined Symbiotic AI and Secrets AI analysis workflow.

Although the standalone Deterministic Engine is not activated, the Symbiotic AI Engine retains its inherently integrated deterministic and AI analysis capabilities.

**Active engines (4):**

- Symbiotic AI Engine (Full)
- Deep AI Audit Engine (Sastria)
- Deep AI Audit Engine (SastriaTwin)
- Secrets AI Engine (Full)

**Planned addition:** Jet AI Engine (not yet integrated).

**Availability:** SAST and MAST.  
**GPU required:** Yes.  
**CLI identifier:** `pure`

### Augmented

Enhances traditional deterministic analysis with AI-assisted vulnerability evaluation, confidence scoring, and false positive reduction. This mode is also planned to incorporate Syhunt’s JET-AI technology, which is currently under development and is intended to provide broader AI-assisted decision-making capabilities beyond false positive reduction.

Unlike the Symbiotic AI mode, during static analysis, Augmented mode uses the Symbiotic AI Engine exclusively for confidence scoring and the Secrets AI Engine exclusively for false positive reduction, rather than activating their full analysis capabilities.

This mode is designed for users who wish to retain traditional rule-based vulnerability detection while benefiting from AI-assisted analysis and improved result quality, without requiring GPU hardware.

**Active engines in SAST (3):**

- Deterministic Engine (Rule-Based)
- Symbiotic AI Engine (Confidence Score Only)
- Secrets AI Engine (FP Reduction Only)

**Planned addition:** Jet AI Engine (not yet integrated).

**Availability:** SAST, DAST, MAST and AAST.  
**GPU required:** No.  
**CLI identifier:** `aug`

### Deterministic

Uses exclusively Syhunt's classic deterministic analysis engine, without activating any AI-powered analysis engines.

This mode provides traditional rule-based vulnerability detection and retains the classic, non-AI scanning approach available in previous versions of Syhunt.

**Active engine (1):**

- Deterministic Engine (Rule-Based)

**Availability:** SAST, DAST, MAST and AAST.  
**GPU required:** No.  
**CLI identifier:** `det`

## AI-Powered Vulnerability Reporting and Remediation

### AI Confidence Score

The Symbiotic AI Engine introduces an AI Confidence Score for reported vulnerabilities, expressed as a percentage from 0% to 100%. This score indicates the AI engine's level of confidence in a reported vulnerability and helps users prioritize findings for review and validation.

The confidence score is distinct from vulnerability severity and should not be interpreted as a guarantee that a finding is a true positive.

Confidence scoring is also available in Augmented mode, in which the Symbiotic AI Engine operates in Confidence Score Only mode during static analysis.

### SurgicalPatch

SurgicalPatch is an AI-powered remediation feature that generates targeted source code patch examples for reported vulnerabilities. In the Web UI, the SurgicalPatch tab in the vulnerability details displays the proposed changes in a diff format, allowing users to review additions and removals and save the proposed patch.

SurgicalPatch is available only when Sastria AI analysis is included in the selected scan configuration, through the **Deep AI Audit** or **Pure AI** engine mode.

AI-generated patches are provided as remediation examples. Users should carefully review, validate, and test the proposed changes before adopting them to ensure that they are secure, appropriate, and compatible with the application.

## System Requirements

Syhunt Hybrid NX can run the Symbiotic AI and Augmented engine modes without a dedicated GPU. A supported GPU can accelerate Symbiotic AI analysis and is required for the Deep AI Audit and Pure AI modes.

The following table summarizes the base system requirements for Syhunt Hybrid NX 7.3.

| Component | Requirements |
|---|---|
| CPU | 4 logical processors minimum; 8 or more recommended. Native Intel/AMD x86-64; Windows 11 on ARM is supported through Prism. ARM-based Linux is not currently supported. |
| RAM | 32 GB minimum; 64 GB recommended. Concurrent scans may require additional memory. |
| Storage | 128 GB free on a fast SSD, plus space for scan data; a 1 TB drive is recommended. Physical systems: M.2 NVMe SSD (PCIe 4.0+). Cloud: NVMe or equivalent SSD with at least 1 GB/s read speed. |
| GPU for advanced AI models | Windows 11 with a supported NVIDIA RTX GPU, or macOS with an Apple M3, M4 or M5 processor. |
| Recommended PC GPU | NVIDIA RTX 5080 (16 GB VRAM) or NVIDIA RTX Spark N1X. |
| Cloud GPU examples | NVIDIA L4 (24 GB), A10G (24 GB) or L40S (48 GB). |
| Operating systems (64-bit) | Windows 11, Windows Server 2019/2022/2025, macOS Sequoia 15.4.1 or later (Apple Silicon), Ubuntu 22.04 LTS or later, or Debian 12 or later. |
| Additional software | Java or Java Headless on Linux and macOS; Wine64 Stable where native binaries are not yet available. Git is optional for Git repository scanning. |
| Internet access | Optional but recommended for code and dynamic scans; certain features require connectivity. |

NVIDIA RTX GPU acceleration on Linux is in development and follows a separate release timeline. Older or lower-end GPUs may work, but compatibility is not guaranteed and deep AI analysis may be significantly slower. HDDs and SATA SSDs may also cause severe performance bottlenecks.

On macOS, Syhunt currently runs through Wine and Apple's Rosetta 2. Hardware is not included with the software license.

For detailed hardware compatibility information, additional requirements, platform-specific limitations and benchmark results, see the official [Syhunt Hybrid NX System Requirements (PDF)](https://www.syhunt.com/docs/various/syhunt-nx-system-requirements.pdf).

## AI Model Installation

The AI-powered analysis engines introduced in Syhunt Hybrid NX require locally installed AI models. These models are distributed separately by Syhunt in the form of ISO images.

### Model Installation Packages

The following ISO images are available for download from Syhunt:

| ISO Image | Package |
|---|---|
| `syhunt-hybrid-nx.iso` | Syhunt Hybrid NX AI Models |
| `syhunt-hybrid-nx-deep.iso` | Syhunt Hybrid NX Deep AI Models |

Each ISO image contains its own model installation package and platform-specific setup programs. The JET-AI model is already included in the model distribution, even though its integration into Syhunt is planned for early 2027. No additional JET-AI model download will be required for users who have installed the corresponding package.

### Installation on Windows

1. Download the appropriate ISO image or images from Syhunt.
2. Mount the ISO image in Windows.
3. Open the mounted drive.
4. Execute `setup.exe`.
5. Follow the on-screen installation instructions.

Repeat the installation procedure for each required ISO image.

### Installation on Linux and macOS

1. Download the appropriate ISO image or images from Syhunt.
2. Mount the ISO image on your operating system.
3. Navigate to the mounted image.
4. Execute `setup.jar` or, alternatively, run `setup.sh` from the terminal.
5. Follow the installation instructions.

To launch the Java-based installer from the terminal:

```sh
java -jar setup.jar
```

Alternatively, to launch the shell-based installer:

```sh
bash setup.sh
```

Repeat the installation procedure for each required ISO image.

### Available Setup Programs

Both ISO images contain their own copies of the following setup programs:

| Setup Program | Supported Operating Systems |
|---|---|
| `setup.exe` | Windows |
| `setup.jar` | Linux and macOS |
| `setup.sh` | Linux and macOS |

The AI models are installed locally and used directly by Syhunt's AI-powered analysis engines. No external AI inference service is required.

## Selecting an Engine Mode

### Web UI

When configuring a scan through the Syhunt Hybrid Web UI, select the desired engine mode from the Engine Mode section of the scan configuration interface.

The available engine modes depend on the type of scan being configured.

Symbiotic AI is the default engine mode for both static and dynamic analysis in the Syhunt Hybrid NX Web UI.

### Command-Line Interface (CLI)

When performing scans through the command-line interface, the desired engine mode can be specified using the `-em` parameter of the `scancode` or `scanurl` command.

**Parameter syntax:** `-em:[engine mode]`

#### Static Analysis (scancode)

The `scancode` command supports all five engine modes.

| Parameter | Engine Mode |
|---|---|
| `-em:symb` | Symbiotic AI |
| `-em:deep` | Deep AI Audit |
| `-em:pure` | Pure AI |
| `-em:aug` | Augmented |
| `-em:det` | Deterministic (Default) |

If the `-em` parameter is omitted, the Deterministic engine mode is currently used by default.

#### Dynamic Analysis (scanurl)

The `scanurl` command supports the following three engine modes.

| Parameter | Engine Mode |
|---|---|
| `-em:symb` | Symbiotic AI (Default) |
| `-em:aug` | Augmented |
| `-em:det` | Deterministic |

If the `-em` parameter is omitted, the Symbiotic AI engine mode is used by default in NX.

The Deep AI Audit (`deep`) and Pure AI (`pure`) engine modes are not available when using the dynamic scanner.

## Default Engine Modes

During the initial release phase of Syhunt Hybrid NX, the default engine mode depends on the scanner and the interface used to initiate a scan.

| Scanner | Web UI (NX) | CLI (NX) |
|---|---|---|
| Static Analysis (SAST) | Symbiotic AI | Deterministic (`det`) |
| Dynamic Analysis (DAST) | Symbiotic AI | Symbiotic AI (`symb`) |

The Deterministic mode has intentionally been retained as the default for the `scancode` command during the initial release phase to preserve existing behavior and minimize disruption to automated scanning workflows, scripts, and CI/CD integrations.

The transition of the `scancode` default to Symbiotic AI is planned to take place following the first round of bug fixes and stabilization updates.

For dynamic analysis, Symbiotic AI is already the default engine mode in both the Web UI and the command-line interface.

To ensure consistent scanning behavior across future releases, users are encouraged to explicitly specify their preferred engine mode when configuring automated scans or CI/CD integrations.

## Licensing and Availability

Access to the new AI-powered capabilities introduced in Syhunt 7.3 is not automatically included in existing licenses and requires a paid license migration.

This decision reflects the substantial investment in research, model training, computational resources, and software development, as well as our ongoing commitment to advancing, refining, and expanding these new AI capabilities in future releases.

The Deterministic mode remains available to existing license holders without requiring migration to Syhunt Hybrid NX.

Access to Syhunt Hybrid NX is subject to the distribution policy described in [Responsible AI and Community Availability](#responsible-ai-and-community-availability).

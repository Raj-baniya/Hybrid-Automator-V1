# 12 — Hybrid Automator: Hybrid Local and 24/7 Cloud (ha-worker) and GPU Compute Architecture (Pure-Prose Implementation Reference)

Document Role: Canonical Split-Engine Cloud Architecture, AWS/GCP/BYO-VPS Setup Wizard & GPU Compute Rules (Stage C & Wave 3)

Target Platform: Windows 10/11 Desktop Studio plus Linux x64/ARM64 Docker Worker ha-worker

Revision Date: December 17, 2026

# 1. Purpose and Problem Solved (Split-Engine Design Without Duplicate Codebases)

Solo operators, freelancers, and small enterprise technical founders routinely encounter an intractable physical constraint when running automated business workloads: standard Windows desktop workstations and personal computing rigs are fundamentally intermittent runtimes. Desktop hardware is deliberately shut down overnight, suspended into S3 or S4 ACPI low-power sleep states, restarted for mandatory operating system maintenance updates, or severed from local broadband connections to conserve electrical power, curb thermal dissipation, eliminate component wear, and respect personal acoustic boundaries. While local workstations remain an optimal, zero-marginal-cost execution environment for interactive daytime workflows, internal disk-bound storage procedures, and specialized desktop automation pipelines, modern commercial infrastructure operates continuously across international time zones. Mission-critical business services—including multi-carrier logistics tracking, round-the-clock conversational customer intake, continuous e-commerce order ingestion, periodic headless web scraping, real-time instant messaging responders, and infrastructure heartbeat verifications—cannot accommodate nightly operational dormancy. Terminating these daemon routines whenever an operator departs their physical desk directly results in dropped consumer inquiries, unfulfilled order exceptions, broken SLA guarantees, and severely degraded transactional integrity.

Hybrid Automator fundamentally eliminates this availability barrier by engineering an enterprise-grade, split-engine architecture wherein identical compiled .haagent automation archives execute seamlessly across both the interactive Windows Desktop Studio and the headless, containerized Linux runtime designated as ha-worker. Crucially, the platform rejects the error-prone pattern of maintaining parallel, divergent desktop and cloud codebases. Instead, the architecture formalizes an exact three-tier execution split: first, the Windows Desktop App (housing the app/ui/ visual studio and local Conductor engine) manages interactive authoring, desktop screen capture, and Win32 automation at zero marginal infrastructure cost; second, the 24/7 Headless Cloud Worker (the ha-worker Linux container) runs an identical Conductor core, sandboxed runner, Fail-Closed Egress Proxy with Linux socket guard, cron scheduler daemon, and an aiogram v3 Telegram Topics Gateway to sustain uninterrupted continuous operations; and third, the GPU Compute Split routes real-time interactive tasks to on-demand per-minute cloud GPU instances while restricting offline exploratory environments strictly to scheduled batch acceleration.

A cornerstone of this split-engine runtime is the rigorous, architectural differentiation governing graphics processing unit (GPU) compute workloads. The system enforces a strict operational split between latency-sensitive interactive GPU operations and asynchronous batch jobs. High-priority, latency-sensitive GPU compute tasks—such as real-time multimodal vision-language loops within the desktop Live Co-Pilot, dynamic speech synthesis bursts, and live on-demand neural inference—are routed exclusively to on-demand cloud virtual machine instances billed on a per-minute basis (such as AWS EC2 G-series or GCP GPU instances) or handled through user-configured Bring-Your-Own-Key (BYOK) hosted model endpoints. These endpoints provide predictable network ingress, persistent hardware availability, and deterministic sub-second responsiveness without cold-boot penalties.

In direct contrast, free and low-cost hosted exploratory environments such as Kaggle Notebooks and Google Colab are strictly restricted to asynchronous, offline, user-initiated batch processing jobs. Kaggle offers approximately 30 hours of free Nvidia Tesla T4 GPU compute per week but enforces a rigid 12-hour maximum execution ceiling per session, while Google Colab limits continuous interactive execution to 12 or 24 hours under paid tiers. Crucially, neither platform provides an authenticated remote-wake REST API, and attempting to trigger or sustain them programmatically from an external orchestrator requires fragile browser emulation and violates Terms of Service restrictions against headless server hosting. Furthermore, these environments suffer from substantial cold-boot latencies of two to five minutes required to provision the virtual environment, install container dependencies, and download multi-gigabyte model weights into memory. Consequently, Kaggle and Google Colab never function as always-on webhook listeners, Telegram responders, or live background workers; they serve solely as scheduled, offline batch acceleration targets for resource-intensive fine-tuning, model quantization, or large-scale media rendering.

# 2. Cloud Platform Roles, Runtime Modes, Approximate Cost Tiers and Constraints

## Windows PC Local Runtime

The physical Windows workstation serves as the primary authoring workstation, interactive development studio, and default execution runtime for all user-facing or platform-locked automation routines. Incurring exactly $0 in marginal infrastructure overhead, its execution lifecycle is strictly tied to the physical ACPI power state of the host computer, executing tasks only while the machine remains active or awake. The Windows client natively hosts the graphical PySide6 studio interface, visual workflow authoring canvases, local file manipulation routines against internal storage drives, and Win32 application automation. Whenever the host computer enters low-power sleep states, powers off, or restarts for system maintenance, an embedded SQLite catchup_queue table captures and buffers every unexecuted scheduled trigger. Upon workstation wake or reboot, the scheduler immediately drains this queue, firing off missed jobs sequentially to guarantee that no local data aggregation or scheduled reporting workflow is dropped due to offline dormancy.

## Amazon AWS Cloud Environment

Amazon Web Services functions as the primary, enterprise-grade cloud hosting environment for always-on execution, running the headless ha-worker container inside a hardened Elastic Compute Cloud (EC2) Linux virtual machine. Configured typically on minimal, cost-optimized baseline instance types such as t4g.small (ARM64 AWS Graviton) or t3.micro (x86_64), AWS hosts the core runtime engine, internal cron scheduling daemon, outbound messaging gateways, and background sync listeners with unbroken availability. Following the expiration of initial cloud free-tier allocations, operational hosting costs settle predictably between $4 and $8 per month under typical execution loads. Crucially, AWS provides instantaneous, on-demand vertical scalability: the orchestration engine can programmatically spin up ephemeral GPU-accelerated virtual machines (such as EC2 G-series instances) on a per-minute billing basis for heavy real-time neural inference or vision processing bursts, cleanly terminating the compute instances the exact second the workflow completes to maintain rigorous budget containment.

## Google Cloud / GCP Environment

Google Cloud Platform serves as a secondary, highly resilient continuous runner and event-driven automation platform. Operators can deploy the runtime either on persistent Compute Engine virtual machine instances (such as e2-micro or e2-small) or through fully managed, serverless container environments via Cloud Run. While continuous Compute Engine instances maintain persistent outbound sockets and long-polling listeners, Cloud Run delivers event-triggered scaling that scales down to zero, billing strictly for the exact CPU-millisecond processing duration of inbound webhook invocations. Following the expiration of standard cloud promotional credits, continuous deployment on GCP averages approximately $6 per month under standard operational density, providing robust geographical redundancy, fault isolation, and flexible scaling models for high-throughput enterprise pipelines.

## Kaggle Notebooks Environment

Kaggle Notebooks provide zero-cost GPU compute capacity allocated primarily for heavy batch processing workloads rather than real-time execution. Users receive an allocation of approximately 30 GPU hours per week utilizing Nvidia Tesla T4 hardware, subject to a strict 12-hour continuous session ceiling and aggressive inactivity timeouts. The platform requires manual user initiation or scripted notebook dispatch, incurring a cold-boot delay between two and five minutes as virtual disk images mount and Python dependencies initialize. Network ingress is entirely inaccessible from the public internet, preventing Kaggle from accepting incoming webhooks, running 24/7 background listeners, or serving live voice agent streams. As a result, its role within the architecture is strictly confined to Wave 3 offline batch acceleration jobs such as language model fine-tuning, parameter quantization, and batched video analysis.

## Google Colab & Colab Pro Environment

Google Colab and Colab Pro deliver cost-effective notebook-based GPU and TPU environments structured for ad-hoc experimentation and extended batch routines. While free tiers provide limited ephemeral hardware, Colab Pro subscriptions (costing approximately $9.99 monthly) grant higher compute unit quotas and access to premium hardware with execution ceilings extending up to 24 continuous hours. However, Google Colab actively restricts persistent server hosting, tunneling hacks, and headless daemon execution under its operational terms, and lacks an official, secure external API for autonomous wake-up. These constraints, combined with mandatory dependency reinstallation upon container initialization, limit Colab strictly to manually triggered, user-supervised offline batch jobs that process large queues of non-urgent tasks before safely self-terminating.

Note: All listed hosting costs, API rates, and cloud tier prices are approximate estimates based on prevailing infrastructure rates as of December 2026 and vary dynamically according to geographic deployment region, resource allocation, and selected subscription tier.

# 3. Execution Target Split (manifest.json Contract)

Every compiled .haagent package declares an explicit execution target contract within its root manifest.json descriptor file. Operating under manifest specification version 2.0, the package configuration explicitly binds package identity and environment capabilities as demonstrated below:

{

"manifest_version": "2.0",

"agent_id": "com.hybridautomator.order_tracker",

"version": "1.4.0",

"execution_target": "any",

"entrypoint": "main.py"

}

## Execution Target Definitions & Workload Classification

Workflows configured with an execution target of "any" encompass roughly 85 to 90 percent of all automated enterprise tasks and represent fully portable, cloud-ready routines capable of executing without modification inside the headless Linux ha-worker container. These workloads depend strictly on standardized networking protocols and platform-independent libraries. Common instances include direct REST, gRPC, and GraphQL integrations with external software-as-a-service platforms (such as Shopify, WooCommerce, Stripe, GitHub, and Google Workspace); headless web browser automation powered by Patchright; continuous delivery and courier logistics polling; bidirectional messaging bots running under aiogram v3; scheduled business data aggregation routines; cloud storage synchronization listeners (monitoring Google Drive, OneDrive, or Dropbox webhooks); and real-time conversational voice agents coordinating audio pipelines via Pipecat. Because these agents never instantiate a graphical window manager, link against Win32 display drivers, or invoke Windows subsystem APIs, they migrate dynamically to remote cloud nodes whenever the primary workstation goes offline.

Conversely, workflows marked with an execution target of "windows_only" account for the remaining 10 to 15 percent of specialized automations that maintain non-negotiable physical dependencies on the native Windows desktop operating system. Foremost among these is the Windows Live Desktop Co-Pilot, an interactive system agent that leverages DXcam for real-time desktop frame scraping at 20 to 60 Hertz, renders low-latency visual HUD overlays and transparent PySide6 annotation canvases, coordinates interactive Paint and Win32 mouse-drag drawing injections, synchronizes hardware access via the named OS mutex Global\HA_DesktopInputMutex, and exercises pre-warmed Windows Job Object desktop controls. Additional "windows_only" routines include legacy Win32, COM, and UI Automation desktop scripting via pywinauto; deep integrations with desktop accounting suites like TallyPrime bound to local loopback ports; and file watchers bound to un-synced physical drive paths or SMB network shares. The Hybrid Automator orchestration engine strictly enforces this architectural boundary: "windows_only" agents are excluded from cloud synchronization bundles, ensuring that ha-worker never attempts to instantiate interactive screen-control or native desktop hooks in a headless environment. Crucially, once a live desktop demonstration session is compiled via the "Show Me Once" recorder into a pure API integration or a headless Patchright web automation .haagent package, that compiled workflow can be safely promoted to "execution_target": "any", allowing it to migrate to the cloud and execute 24/7 on ha-worker without requiring an active Windows workstation.

# 4. Database Schema Additions (app.db Stage C Alembic Migrations)

To support distributed execution leases and multi-node tracking without destabilizing earlier development foundations, all database changes are introduced strictly during Stage C via a dedicated Alembic migration script, designated as 20261214_stage_c_cloud_worker_leases.py. Isolating these schema alterations to Stage C ensures that the foundational Stage 0 and Wave 1 local desktop runtimes remain clean, lightweight, and unencumbered by distributed systems logic prior to the activation of commercial cloud synchronization. The complete, non-destructive migration DDL is defined as follows:

-- Alembic Migration: 20261214_stage_c_cloud_worker_leases.py

ALTER TABLE agents ADD COLUMN execution_target TEXT NOT NULL DEFAULT 'any';

ALTER TABLE agents ADD COLUMN lease_owner TEXT NOT NULL DEFAULT 'local';

ALTER TABLE agents ADD COLUMN lease_expires_at TEXT;

CREATE TABLE cloud_nodes (

node_id TEXT PRIMARY KEY,

provider TEXT NOT NULL,

region TEXT NOT NULL,

status TEXT NOT NULL,

last_heartbeat TEXT NOT NULL,

paired_at TEXT NOT NULL

);

CREATE INDEX idx_agents_lease ON agents(lease_owner, lease_expires_at);

The structural modifications applied to the central agents table establish deterministic multi-node execution fencing to eliminate split-brain conditions. The newly added execution_target column strictly mirrors the package manifest contract, ensuring that the cloud dispatcher never evaluates or schedules agents marked for local execution only. The lease_owner column identifies the specific active node—either the primary 'local' desktop instance or a uniquely identified remote cloud container ID—currently possessing exclusive execution authorization. Concurrently, the lease_expires_at column records an absolute ISO-8601 UTC timestamp defining the exact second at which the distributed lock lapses. If an active execution node suffers an ungraceful hardware failure, kernel panic, or sudden network disconnection, this expiration timestamp allows standby nodes to reclaim execution ownership safely without requiring manual intervention.

The newly created cloud_nodes table provides authoritative state tracking and cluster membership for paired remote compute environments. Each remote worker is uniquely indexed via its primary key node_id, while non-nullable text attributes record the infrastructure provider (such as AWS, GCP, or a generic VPS), physical cloud region, and current cluster lifecycle status (tracking transitions across 'pending', 'paired', 'active', and 'unreachable'). The last_heartbeat and paired_at timestamp columns provide an immutable timeline of container liveness and telemetry. Finally, the composite index idx_agents_lease indexes both the lease_owner and lease_expires_at columns simultaneously. This allows the local desktop conductor and remote cloud daemons to execute high-frequency lease validation, lock renewal, and stale lock reclamation queries with sub-millisecond execution times, preventing locking latency from impacting scheduled automation triggers.

This unified schema structure—defining execution_target, lease_owner, and lease_expires_at on the agents table, coupled with the cloud_nodes table containing node_id, provider, region, status, last_heartbeat, and paired_at—represents the single canonical Stage C migration matching Doc 07 Module C.5, formally superseding earlier draft nomenclature such as separate agent_leases tables or legacy id and node_name identifiers.

# 5. All Three Cloud Setup and Provisioning Paths

## Path A: Managed Cloud Add-On Walkthrough

Regardless of the specific hosting infrastructure selected, all cloud provisioning models in Hybrid Automator converge on a unified, cryptographically verified initialization workflow. The desktop client studio and remote cloud nodes establish a mutual root of trust by completing a transient, six-digit pairing handshake over TLS. Once identity is verified and the remote node is registered into the local database, the client compiles and transmits an Argon2id-encrypted .habackup snapshot. This synchronization archive transports all qualified automation packages, configuration state, and environmental credentials directly into ephemeral container memory, establishing identical runtime state across physical boundaries without requiring persistent cloud disk writes.

Path A delivers a completely automated, zero-configuration cloud onboarding experience tailored specifically for small business operators, non-technical solo entrepreneurs, and users who prefer not to manage cloud infrastructure directly. Inside the PySide6 desktop client interface, the operator navigates to the Cloud Synchronization settings and toggles the single control labeled "Run 24/7 in Cloud". This action initiates a secure recurring subscription modal powered by the Razorpay payment gateway, offering tiered pricing at approximately ₹799 to ₹1,299 per month for domestic Indian users, or $12 to $19 per month for international accounts.

Upon verified payment confirmation, the central backend management system provisions a dedicated, single-tenant Linux worker virtual container isolated entirely from other user environments. This container instance is cryptographically bound to the user's cryptographic deployment license file (license.lic) using mutual Transport Layer Security (mTLS) certificate verification. Once the mTLS tunnel is established, the local desktop client automatically exports qualified "any" target .haagent packages along with an encrypted configuration backup snapshot (.habackup), transferring runtime state seamlessly to the cloud worker without requiring any command-line input, manual server configuration, or networking adjustments from the operator.

Unit-Economics Reality Check: The introductory price band of approximately ₹799 to ₹1,299 per month for India ($12 to $19 per month globally) serves strictly as an unvalidated launch estimate that faces substantial gross margin compression once underlying virtual machine compute ($4 to $8 monthly), persistent block storage, snapshot backups, outbound network bandwidth, payment gateway processing charges (approximately 2% plus GST), and ongoing technical support labor are factored in. Leadership recommends establishing Bring-Your-Own-Cloud (Path B and Path C) as the primary default, zero-margin-risk onboarding mechanism, while validating true cost-to-serve metrics across the initial cohort of 10 paid accounts before testing recalibrated Managed Cloud SLA pricing positioned closer to ₹1,499 to ₹2,499 per month domestically ($19 to $29 per month globally).

## Path B: Bring-Your-Own-Cloud API Provisioning Walkthrough

Path B caters to advanced technical operators, system administrators, and engineering organizations maintaining existing infrastructure across Amazon Web Services, Google Cloud Platform, DigitalOcean, or Hetzner Cloud. In this Bring-Your-Own-Cloud workflow, the operator supplies native cloud infrastructure API credentials—such as AWS IAM access keys, GCP Service Account JSON keys, or cloud provider personal access tokens—directly into the Client Console Settings panel.

Security isolation is enforced at the hardware-credential boundary: sensitive cloud access keys are encrypted directly using the native Windows Data Protection API (DPAPI) via the internal secrets module (app/core/secrets_vault.py). Under no circumstances are raw credentials written into plaintext configuration files, database tables, or standard application debug logs. Using these protected keys, the desktop client invokes the provider's REST API to dispatch an automated instance creation request, attaching a standardized, hardened cloud-init bootstrap script.

The cloud-init routine executes foundational operating system hardening automatically upon first boot, provisioning the complete remote environment in approximately 60 seconds. It configures the Uncomplicated Firewall (UFW) to block all unsolicited inbound traffic, initializes Fail2Ban to prevent brute-force intrusion, configures automated unattended Linux security updates, installs the standard Docker Engine container runtime, and pulls the production container image. Simultaneously, the desktop client generates an Ed25519 SSH keypair, establishes secure administrative access, launches the ha-worker container, and executes a one-time 6-digit cryptographic handshake to pair the node with the local management database.

## Path C: Guided Manual Setup Wizard Walkthrough

Path C provides an interactive, guided manual deployment wizard tailored for users who manage private virtual private servers, home-lab clusters, edge devices, or co-located Linux bare-metal hardware. The desktop client guides the operator through an automated pre-flight diagnostic procedure over a user-authenticated SSH session. This validation script verifies network reachability, verifies the underlying CPU architecture (supporting both x86_64 and ARM64 platforms), confirms a minimum threshold of one gigabyte of available RAM, verifies at least ten gigabytes of unallocated disk storage, and validates that the host Docker daemon is active and responsive.

Once pre-flight checks pass successfully, the desktop wizard generates a standardized, single-line launch command tailored for immediate execution on the remote host:

docker run -d --restart=unless-stopped --name ha-worker ghcr.io/hybrid-automator/ha-worker:latest --pair-code=XXXXXX

For production VPS deployments, this execution syntax should be hardened by appending essential container defense flags: enforcing a read-only root filesystem via --read-only accompanied by ephemeral --tmpfs mounts for runtime scratch space and unpacked secrets, establishing strict resource governance through explicit --memory and --cpus allocation ceilings, and preventing privilege escalation with --security-opt no-new-privileges:true.

The operator executes this command in their remote shell, starting the official worker container published on GitHub Container Registry. Upon boot, the worker generates a transient, cryptographically pseudo-random 6-digit verification code displayed in the container logs or terminal stdout. The operator enters this 6-digit code into the desktop client interface to finalize mutual authentication, establish public-key pinning, register the new node into cloud_nodes, and initiate initial encrypted package synchronization.

# 6. Runtime Lifecycle, Security Parity and Sync Rules

To prevent catastrophic split-brain execution scenarios where both the local desktop and the remote cloud worker process the same workflow simultaneously, Hybrid Automator enforces a centralized, distributed execution lease coordinator. Each qualified automation agent maintains an active ownership lock governed by the lease_owner and lease_expires_at database columns. The active host node must renew this lease atomically every 60 seconds using a monotonic timestamp clock. If the active host powers off, loses network access, or crashes unexpectedly, the lease expires after its 60-second window elapses, enabling the backup node to reclaim ownership cleanly without race conditions. This invariant is vital for messaging gateways such as Telegram bots running under aiogram v3, where Telegram's strict single-consumer constraint on the getUpdates long-polling method causes immediate HTTP 409 Conflict errors if multiple processes connect concurrently.

The network architecture of ha-worker adheres to a strict Zero Open Inbound Ports design pattern. The remote container operates entirely without listening network interfaces, requiring no public IP address, dynamic DNS configuration, custom domain mapping, port forwarding, or reverse proxy ingress controllers like Nginx or Caddy. Instead, the container establishes only outbound, TLS-encrypted connections. External triggers are ingested exclusively via outbound long-polling to the Telegram Bot API or through persistent outbound websocket connections maintained with the central management gateway. This design sharply reduces the external attack surface, eliminating exposed listening ports and unauthorized ingress probing.

Credential synchronization across physical boundaries relies on an encrypted secret transport mechanism built into the .habackup archive specification. Sensitive API tokens, passwords, and private certificates extracted from the local Windows DPAPI vault are immediately encrypted using AES-256-GCM, with encryption keys derived via the memory-hard Argon2id key-derivation function. When transferred to the remote cloud worker over mTLS, the archive is unpacked exclusively into volatile memory or an ephemeral, memory-backed tmpfs filesystem keyring. Secrets are never persisted to physical disk on the cloud virtual instance and are actively zeroized in memory upon worker process shutdown or container restart; however, operators of self-managed VPS hosts must ensure corresponding OS-level swap protections are in place—such as explicitly disabling swap or enforcing tmpfs-only mount permissions—to prevent volatile memory from inadvertently writing to disk swap space.

Security parity between the local Windows desktop environment and the remote Linux container is maintained through fail-closed enforcement invariants. The cloud container executes the identical static analysis boundaries defined in ast_gate.py, rejecting unvetted module imports and unauthorized system evaluations before execution. Network requests are monitored by the internal egress proxy (egress_proxy.py) paired with low-level Linux socket guards to enforce domain allow-listing. File mutations trigger automated snapshot checkpoints via the Time-Machine Undo engine utilizing Zstandard-compressed tar archives (files.tar.zst). Furthermore, sensitive Human-In-The-Loop (HITL) approval actions executed via Telegram callbacks require single-use, cryptographically verified HMAC tokens that expire automatically after 15 minutes, completely mitigating replay attacks.

When the primary Windows workstation wakes from sleep or is powered back on, the desktop client initializes an automated wake reconciliation routine. The client connects securely to the remote ha-worker node, pauses cloud cron scheduling, and reclaims the active execution lease. During this reconciliation phase, the desktop fetches all un-synced overnight run logs, token consumption metrics, execution receipts, and local data.db SQLite database diffs, merging them deterministically into the local client repository to ensure comprehensive audit visibility.

# 7. Phased Implementation Alignment

Stage 0 and Wave 1 (encompassing stages S01 through S10) establish the fundamental architectural invariants across the native Windows desktop environment. Development during this baseline phase mandates strict usage of the standard Python pathlib.Path library across all filesystem routines to ensure complete path and operating system independence, strictly prohibiting hardcoded Windows backslashes. It further enforces clean architectural boundaries between the visual PySide6 studio shell, the orchestration engine conductor, modular skill packs, and the sandboxed Python execution core, laying the necessary decoupling required for subsequent remote execution.

Stage C introduces commercial cloud deployment capabilities and distributed operational infrastructure. During this milestone, the engineering team packages and publishes the official, production-hardened ha-worker Linux container image across major public container registries. Stage C integrates runtime validation for the execution_target manifest attribute, implements distributed single-owner execution lease management, enables Argon2id-encrypted .habackup vault synchronization, and rolls out the 3-mode Cloud Provisioning Wizard directly within the PySide6 desktop client interface.

Wave 3 (encompassing stages S28 through S30) activates the advanced hybrid GPU compute tier. This final phase introduces dispatch tooling for user-initiated, offline batch processing jobs across Kaggle Notebooks and Google Colab environments, while simultaneously integrating dynamic, on-demand GPU instance orchestration across AWS EC2 and GCP. All high-cost compute operations within Wave 3 are bounded by strict cost-mode budget caps, real-time token tracking, and mandatory Telegram-based Human-In-The-Loop approval gates, ensuring complete operational and financial control across the entire compute lifecycle.

# GitHub Debugging Workflows

## 💡 What Are the GitHub Debugging Workflows?

This repository contains GitHub Workflows for debugging GitHub Workflow instances interactively using SSH access via a [Tailscale](https://tailscale.com/) VPN:

* Ubuntu Debugging Workflow:
  [`.github/workflows/debug-tailscale-ubuntu.yaml`](.github/workflows/debug-tailscale-ubuntu.yaml)
* Debian Debugging Workflow:
  [`.github/workflows/debug-tailscale-debian.yaml`](.github/workflows/debug-tailscale-debian.yaml)
* FreeBSD Debugging Workflow:
  [`.github/workflows/debug-tailscale-freebsd.yaml`](.github/workflows/debug-tailscale-freebsd.yaml)
* NetBSD Debugging Workflow:
  [`.github/workflows/debug-tailscale-netbsd.yaml`](.github/workflows/debug-tailscale-netbsd.yaml)
* OpenBSD Debugging Workflow:
  [`.github/workflows/debug-tailscale-openbsd.yaml`](.github/workflows/debug-tailscale-openbsd.yaml)
* Solaris (OpenIndiana) Debugging Workflow:
  [`.github/workflows/debug-tailscale-openindiana.yaml`](.github/workflows/debug-tailscale-openindiana.yaml)
* macOS Debugging Workflow:
  [`.github/workflows/debug-tailscale-macos.yaml`](.github/workflows/debug-tailscale-macos.yaml)
* Windows Debugging Workflow:
  [`.github/workflows/debug-tailscale-windows.yaml`](.github/workflows/debug-tailscale-windows.yaml)

Each debugging workflow performs the following steps:

1. Installs Tailscale and sets up a Tailscale VPN tunnel to allow SSH access to the instance.
2. Installs build dependencies, particularly for build tests of:

   - [System-Tools](https://github.com/dreibh/system-tools/) (see [System-Tools – Tools for Basic System Management](https://www.nntb.no/~dreibh/system-tools/))
   - [Virtual Machine Image Builder and System Installation Scripts](https://github.com/simula/nornet-vmimage-builder-scripts/) (see [Virtual Machine Image Builder and System Installation Scripts](https://www.nntb.no/~dreibh/vmimage-builder-scripts/))
   - [HiPerConTracer](https://github.com/dreibh/hipercontracer/) (see [HiPerConTracer – High-Performance Connectivity Tracer](https://www.nntb.no/~dreibh/hipercontracer/))
   - [NetPerfMeter](https://github.com/dreibh/netperfmeter/) (see [NetPerfMeter – A TCP/MPTCP/UDP/SCTP/DCCP Network Performance Meter Tool](https://www.nntb.no/~dreibh/netperfmeter/))
   - [SubNetCalc](https://github.com/dreibh/subnetcalc/) (see [SubNetCalc – An IPv4/IPv6 Subnet Calculator](https://www.nntb.no/~dreibh/subnetcalc/))
   - [Dynamic Multi-Homing Setup (DynMHS)](https://www.nntb.no/~dreibh/dynmhs/)
   - [BibTeXConv](https://github.com/dreibh/bibtexconv/) (see [BibTeXConv – A BibTeX File Converter](https://www.nntb.no/~dreibh/bibtexconv/))
   - [FractGen](https://github.com/dreibh/fractgen/) (see [FractGen – An Extensible Fractal Generator](https://www.nntb.no/~dreibh/fractalgenerator/))

3. Configures the environment to make debugging more comfortable.

## 💻 Access to Workflow Instances via SSH

### Prepare a Client Machine

1. Set up a [Tailscale](https://tailscale.com/) VPN, e.g., in an Ubuntu VM or container:

   ```bash
   curl -fsSL https://tailscale.com/install.sh | sh
   sudo tailscale up
   ```

   It is strongly recommended to install [System-Tools](https://www.nntb.no/~dreibh/system-tools/) as well:

   ```bash
   sudo apt-add-repository -y ppa:dreibh/ppa
   sudo apt install -y td-system-tools-basic
   ```

   Run `System-Info` and verify that a `tailscale0` network interface with Tailscale IP addresses is listed.

2. Generate an **ephemeral** authentication key:

   * In [Tailscale](https://console.tailscale.com/), under
     [Tailscale Admin Console](https://console.tailscale.com/admin) /
     [Settings](https://console.tailscale.com/admin/settings/) /
     [Keys](https://console.tailscale.com/admin/settings/keys),
     click **Generate auth key**:

     - Reusable: **ON**
     - Ephemeral: **ON**

     Copy the authentication token before saving.

   * Note: This token expires and must be renewed before its expiration date.

3. Set the authentication key in GitHub:

   In [GitHub](https://github.com/) for *your* repository, under
   [Settings](https://github.com/dreibh/github-debugging-workflows/settings/) /
   [Secrets and Variables](https://github.com/dreibh/github-debugging-workflows/settings/secrets) /
   [Actions](https://github.com/dreibh/github-debugging-workflows/settings/secrets/actions)
   (the URLs here point to *this* repository), click **New repository secret**:

   - Name: `TAILSCALE_AUTHKEY` (the name **must** match)
   - Value: *(your Tailscale token)*

   Update this secret whenever you renew the token.

### Add the Debugging Workflows to Your Repository

Copy the workflow YAML files from [`.github/workflows`](.github/workflows/) in *this* repository to the corresponding directory in *your* repository:

* Ubuntu Debugging Workflow:
  [`.github/workflows/debug-tailscale-ubuntu.yaml`](.github/workflows/debug-tailscale-ubuntu.yaml)
* Debian Debugging Workflow:
  [`.github/workflows/debug-tailscale-debian.yaml`](.github/workflows/debug-tailscale-debian.yaml)
* FreeBSD Debugging Workflow:
  [`.github/workflows/debug-tailscale-freebsd.yaml`](.github/workflows/debug-tailscale-freebsd.yaml)
* NetBSD Debugging Workflow:
  [`.github/workflows/debug-tailscale-netbsd.yaml`](.github/workflows/debug-tailscale-netbsd.yaml)
* OpenBSD Debugging Workflow:
  [`.github/workflows/debug-tailscale-openbsd.yaml`](.github/workflows/debug-tailscale-openbsd.yaml)
* Solaris (OpenIndiana) Debugging Workflow:
  [`.github/workflows/debug-tailscale-openindiana.yaml`](.github/workflows/debug-tailscale-openindiana.yaml)
* macOS Debugging Workflow:
  [`.github/workflows/debug-tailscale-macos.yaml`](.github/workflows/debug-tailscale-macos.yaml)
* Windows Debugging Workflow:
  [`.github/workflows/debug-tailscale-windows.yaml`](.github/workflows/debug-tailscale-windows.yaml)

If you plan to start instances automatically (see below), also copy [`connect-to-runner`](connect-to-runner) into your repository or add it to your `PATH`.

Add the files, commit, and push.

### Manually Start a Debug Instance on GitHub

1. Log in to [GitHub](https://github.com/) and navigate to *your* repository.

2. Click **Actions** to see the debugging workflows:

   * Ubuntu Debugging Workflow via Tailscale
   * Debian Debugging Workflow via Tailscale
   * FreeBSD Debugging Workflow via Tailscale
   * NetBSD Debugging Workflow via Tailscale
   * OpenBSD Debugging Workflow via Tailscale
   * Solaris (OpenIndiana) Debugging Workflow via Tailscale
   * macOS Debugging Workflow via Tailscale
   * Windows Debugging Workflow via Tailscale

   Select a workflow (e.g., "macOS Debugging Workflow via Tailscale") and click **Run workflow** to start it.

3. Open the log of the running instance and look for the Tailscale SSH details:

   ```text
   ====== 2026-10-09 07:50:35 +0000 ==========================================
   Tailscale IPs: 100.100.210.26 fd7a:115c:a1e0::892a:d21b
   Connect via SSH using:
   * ssh runner@100.100.210.26
   * ssh runner@fd7a:115c:a1e0::892a:d21b
   SSH key fingerprints:
   * #1: SHA256:hiJFRr3JzLwHMfHci6Uu3N2sH6IxndWxS21nRrbf18k (ECDSA 256)
   * #2: SHA256:W1Rh/k/tWxgJFSwvzf/E3mzaJvCIXpNtUl/e1bYMRCo (ED25519 256)
   * #3: SHA256:+g20wQO5bJyYRO4aYq/utzpc47Pi9Iavt9nUwvmdSmE (RSA 3072)
   ===========================================================================
   ```

4. Run the displayed SSH command from the client machine, e.g.:

   ```bash
   ssh runner@100.100.210.26
   ```

   Authenticate using your GitHub SSH key.

### Automatically Start a Debug Instance on GitHub

[`connect-to-runner`](connect-to-runner) automatically starts an instance using the [GitHub CLI](https://cli.github.com/), queries Tailscale for the status and IP address, displays the login information, and opens an SSH session to the instance.

1. Install the [GitHub CLI](https://cli.github.com/), e.g., on Ubuntu:

   ```bash
   sudo apt install -y gh
   ```

   Configure authentication:

   ```bash
   gh auth login
   ```

2. Run [`connect-to-runner`](connect-to-runner) from within *your* repository:

   * If Tailscale is running on the same machine:

     ```bash
     ./connect-to-runner WORKFLOW_YAML_FILE
     ```

     The workflow `WORKFLOW_YAML_FILE` must exist under [`.github/workflows`](.github/workflows/), e.g.,
     [`debug-tailscale-ubuntu.yaml`](.github/workflows/debug-tailscale-ubuntu.yaml),
     [`debug-tailscale-debian.yaml`](.github/workflows/debug-tailscale-debian.yaml),
     [`debug-tailscale-freebsd.yaml`](.github/workflows/debug-tailscale-freebsd.yaml),
     [`debug-tailscale-netbsd.yaml`](.github/workflows/debug-tailscale-netbsd.yaml),
     [`debug-tailscale-openbsd.yaml`](.github/workflows/debug-tailscale-openbsd.yaml),
     [`debug-tailscale-openindiana.yaml`](.github/workflows/debug-tailscale-openindiana.yaml),
     [`debug-tailscale-macos.yaml`](.github/workflows/debug-tailscale-macos.yaml), or
     [`debug-tailscale-windows.yaml`](.github/workflows/debug-tailscale-windows.yaml) in *this* repository.

     Example:

     ```bash
     ./connect-to-runner debug-tailscale-ubuntu.yaml
     ```

   * If Tailscale is running on a different machine, specify an SSH proxy setting for the Tailscale machine as well:

     ```bash
     ./connect-to-runner -J USER@PROXY WORKFLOW_YAML_FILE
     ```

     `USER@PROXY` is the SSH login for the Tailscale machine.

     Example:

     ```bash
     ./connect-to-runner -J user@192.0.2.10 debug-tailscale-ubuntu.yaml
     ```

## 🔗 Useful Links

### System Management Software

* [System-Tools – Tools for Basic System Management](https://www.nntb.no/~dreibh/system-tools/)
* [Build-Tools – Tools for Software Packaging](https://www.nntb.no/~dreibh/build-tools/)
* [Virtual Machine Image Builder and System Installation Scripts](https://www.nntb.no/~dreibh/vmimage-builder-scripts/)

### Networking Software

* [NetPerfMeter – A TCP/MPTCP/UDP/SCTP/DCCP Network Performance Meter Tool](https://www.nntb.no/~dreibh/netperfmeter/)
* [HiPerConTracer – High-Performance Connectivity Tracer](https://www.nntb.no/~dreibh/hipercontracer/)
* [SubNetCalc – An IPv4/IPv6 Subnet Calculator](https://www.nntb.no/~dreibh/subnetcalc/)
* [Dynamic Multi-Homing Setup (DynMHS)](https://www.nntb.no/~dreibh/dynmhs/)

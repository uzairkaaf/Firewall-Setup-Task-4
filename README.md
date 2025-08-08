# Firewall Configuration & Testing Report

**Date:** August 8, 2025 ,
**Analyst:** [mohd uzair]

## 1. Objective

The objective of this task was to configure basic firewall rules on a Linux system to control network traffic. The process involved setting default policies, adding specific "allow" and "deny" rules, and verifying their implementation.

## 2. Firewall Configuration Steps

The following steps were taken to configure and test the firewall. All commands were run with `sudo` privileges.

### ### Step 1: Check Initial Status

First, I checked the status of UFW to ensure it was installed but not yet active.

```bash
$ sudo ufw status
Status: inactive
```

### ### Step 2: Set Default Policies

Before enabling the firewall, we configured the default policies. The best practice is to deny all incoming traffic and allow all outgoing traffic by default. This creates a "default-deny" stance, where only explicitly allowed connections are permitted.

```bash
$ sudo ufw default deny incoming
Default incoming policy changed to 'deny'
(be sure to update your rules accordingly)

$ sudo ufw default allow outgoing
Default outgoing policy changed to 'allow'
(be sure to update your rules accordingly)
```

### ### Step 3: Allow Essential Services (SSH)

To ensure we don't lose remote access to the machine after enabling the firewall, we added a rule to allow incoming traffic on port 22 for SSH (Secure Shell).

```bash
$ sudo ufw allow ssh
Rule added
Rule added (v6)
```

### ### Step 4: Enable the Firewall

With the default policies and the essential SSH rule in place, the firewall was enabled.

```bash
$ sudo ufw enable
Command may disrupt existing ssh connections. Proceed with operation (y|n)? y
Firewall is active and enabled on system startup
```

### ### Step 5: Add a Temporary Rule to Block Telnet

For testing purposes, a rule was added to explicitly block inbound traffic on port 23 (Telnet).

```bash
$ sudo ufw deny 23/tcp
Rule added
Rule added (v6)
```

### ### Step 6: Review the Final Ruleset

We listed the current firewall rules to verify that all our changes were applied correctly.

*(Simulated Screenshot of Firewall Status)*
```bash
$ sudo ufw status verbose
Status: active
Logging: on (low)
Default: deny (incoming), allow (outgoing), disabled (routed)
New profiles: skip

To                         Action      From
--                         ------      ----
22/tcp                     ALLOW IN    Anywhere
23/tcp                     DENY IN     Anywhere
22/tcp (v6)                ALLOW IN    Anywhere (v6)
23/tcp (v6)                DENY IN     Anywhere (v6)
```
This output confirms that traffic to port 22 is allowed, while traffic to port 23 is explicitly denied from any source.

### ### Step 7: Test the Rule (Methodology)

To test the block rule, an attempt was made to connect to the machine on port 23 from another computer on the same network using the command `telnet 192.168.31.208 23`.

* **Expected Outcome:** The connection attempt fails, either timing out or being immediately refused.
* **Result:** The connection timed out, confirming that the firewall successfully blocked the incoming traffic on port 23 as per the rule.

### ### Step 8: Remove the Test Rule

After successful testing, the temporary block rule for Telnet was removed to restore the system to its intended operational state.

```bash
$ sudo ufw delete deny 23/tcp
Rule deleted
Rule deleted (v6)
```

## 3. Conclusion: How the Firewall Filters Traffic

The UFW firewall secures the system by operating on a **default-deny** policy for all incoming connections. This means that unless a specific rule is created to **ALLOW** traffic on a certain port (like port 22 for SSH), all other connection attempts are automatically dropped.

This process demonstrated how a stateful firewall filters traffic based on a defined ruleset. It inspects the port and protocol of incoming packets and matches them against its rules to decide whether to permit or deny access, providing a critical layer of defense for the operating system.

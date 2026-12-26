<p align="center"> <img src="https://raw.githubusercontent.com/qeeqbox/ddos-attack/main/content/ddos-attack.svg"></p>

A Distributed Denial-of-Service (DDoS) attack is a cybersecurity threat in which an attacker uses multiple sources to flood a targeted server, application, or network with overwhelming traffic or requests. The goal is to exhaust resources and render services unavailable to legitimate users.

Unlike a Denial-of-Service (DoS) attack, which typically comes from a single source, a DDoS attack distributes traffic across many sources. Attackers often do this by controlling a botnet of compromised computers, servers, and Internet of Things (IoT) devices, or by exploiting third-party servers through reflection and amplification techniques.

## How a DDoS Attack Works
1. Source Acquisition: The attacker gains access to multiple devices through malware or vulnerabilities, creating a botnet. Alternatively, they may prepare spoofed requests to prompt reflection and amplification from exposed third-party services.
2. Infrastructure Assembly: The compromised devices are organized under command-and-control channels, or the attacker identifies targets that can reflect and amplify their attack.
3. Attack Coordination: The attacker directs the distributed sources or triggers amplified responses aimed at the target.
4. Traffic Overload: The target receives an excessive volume of requests or packets from numerous distinct IP addresses or network paths simultaneously.
5. Resource Exhaustion: Network resources such as bandwidth, CPU, memory, or connection tables become saturated across links, load balancers, or application tiers.
6. Service Disruption: Legitimate users experience high latency, dropped connections, or complete service outages.

## DDoS Attack Impact
- Service Unavailability: Legitimate users cannot access websites, applications, APIs, or network services.
- Performance Degradation: Users experience high latency, dropped packets, and slow response times.
- Resource Exhaustion: CPU, memory, bandwidth, or connection limits reach saturation.
- Business Disruption: Day-to-day operations, transactions, and customer support services are stalled.
- Financial Loss: Outages can lead to lost revenue, costs related to incident response and recovery, and potential penalties for failing to meet Service Level Agreements (SLAs).
- Reputational Damage: Frequent downtime damages customer trust and undermines brand credibility.
- Infrastructure Disruption: Related internal services and applications may fail or experience cascading issues.

## DDoS Attack Mitigating
- Dedicated Protection Services: Utilize specialized services, such as cloud-based mitigation and traffic scrubbing platforms, to detect, filter, and absorb malicious traffic before it overloads local infrastructure.
- Traffic Filtering: Filter out unwanted, spoofed, malformed, or anomalous traffic based on source patterns, protocol characteristics, and behavioral indicators before it reaches critical systems.
- Rate Limiting: Implement rate limits for clients, IP addresses, sessions, or tokens at both the network and application layers to control excessive requests or connections.
- Web Application Firewalls (WAF): Inspect HTTP/HTTPS traffic to identify and block abusive request floods, malicious bots, and application-layer attacks.
- Load Balancing: Distribute legitimate traffic across multiple healthy servers or availability zones to prevent any single server from becoming overwhelmed.
- Resource Monitoring and Alerting: Continuously monitor CPU usage, memory, bandwidth, packet rates, and connection counts to detect unusual activity and trigger automated responses.
- Intrusion Detection and Prevention Systems (IDS/IPS): Identify suspicious traffic patterns and behaviors, blocking known attack signatures or anomalous traffic.
- Connection Management: Enforce connection timeouts, backlog limits, and per-client connection caps to prevent idle, excessive, or half-open connections from consuming system resources.
- Incident Response Planning: Establish clear procedures for attack detection, traffic filtering, mitigation, escalation, service restoration, and post-incident recovery.
- Redundancy and Scalability: Implement redundant infrastructure and scalable resources to maintain service availability during unexpected traffic spikes and resource-intensive attacks.
- Anycast Network Distribution: Route incoming traffic to the nearest healthy edge node within a distributed network. This helps absorb large traffic volumes and mitigate the impact of geographically distributed attacks, making it especially useful for DDoS mitigation.
- ISP and Upstream Provider Coordination: Collaborate with internet service providers and upstream network carriers to implement traffic filtering, scrubbing, or null-routing when network links are saturated.
- Regular Security Testing: Conduct controlled security exercises and resilience testing to evaluate system capacity, failover mechanisms, traffic filtering, mitigation procedures, and recovery capabilities.

## Example

Clone this current repo recursively
```sh
git clone --recurse-submodules https://github.com/qeeqbox/ddos-attack
```
Run the webapp using Python
```sh
python3 ddos-attack/vulnerable-web-app/webapp.py
```
Change the max-clients value in the config.xml to 2
<p align="center"> <img src="https://raw.githubusercontent.com/qeeqbox/ddos-attack/main/content/1.png"></p>
Open the webapp stats page in your browser 127.0.0.1:5142/stats
<p align="center"> <img src="https://raw.githubusercontent.com/qeeqbox/ddos-attack/main/content/2.png"></p>
Modify the script so that 5 PCs send 1 request sequentially, waiting 2 seconds between each request
<p align="center"> <img src="https://raw.githubusercontent.com/qeeqbox/ddos-attack/main/content/3.png"></p>
Rut it, all five clients sent the requests simultaneously, but only two successfully received them

```sh
Device 5 | Client 1 | Status 200 | 1.01s
Device 4 | Client 1 | Status 200 | 1.01s
Device 1 | Client 1 | Failed
Device 2 | Client 1 | Failed
Device 3 | Client 1 | Failed
```

The app may also show broken pip errors
```sh
[127.0.0.1] [25/Dec/2026 15:10:35] "GET /stats HTTP/1.1" 200 -
Error: [Errno 32] Broken pipe
[127.0.0.1] [25/Dec/2026 15:10:36] "GET /stats HTTP/1.1" 200 -
```

## Code
When a user interacts with the app, a semaphore limits the number of threads or processes that can access a shared resource simultaneously.

```py
def handle(self):
    try:
        with SEMAPHORE_LOCK:
            super().handle()
    except Exception as error:
        self.close_connection = True
        print(f"Error: {error}", flush=True)
```

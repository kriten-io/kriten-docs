# Ansible Automation Platform

The primary difference is that Red Hat Ansible Automation Platform (AAP) is a comprehensive, enterprise-licensed ecosystem built specifically around Ansible, whereas Kriten is an open-source, language-agnostic API execution engine that wraps any containerized script (including Ansible) into a REST API.
While both tools help teams safely share, govern, and scale automation routines, they take very different architectural approaches.

## Core Comparison

| Feature | Red Hat Ansible Automation Platform (AAP) | Kriten
|---------|-------------------------------------------|--------|
| Primary Focus | End-to-end management and orchestration specifically for Ansible content. | API-first execution of scripts written in any programming language. |
| Supported Tools | Primarily YAML-based Ansible playbooks and certified collections. | Language-agnostic (Python, Nornir, Bash, Go, Ansible, etc.) packaged in containers.|
| Execution Architecture | Uses a control plane and execution nodes (Automation Mesh) on RHEL or OpenShift.| Kubernetes-native; spins up ephemeral Kubernetes jobs for each task execution. |
| API & Integration | Provides a central REST API and web UI with built-in surveys and job templates. | Automatically turns each script into a standalone REST API endpoint with OpenAPI schema validation.|
| Licensing & Cost | Commercial Red Hat subscription priced by managed node count. (AWX is the free upstream project). | 100% open-source and free to use without node or execution limits, with optional paid support.|

## Key Differences Explained

- Ecosystem vs. Wrapper: AAP is a full-featured automation framework. It includes its own inventory management, private content hubs, visual workflow builders, and certified vendor integrations. Kriten is intentionally lightweight. It does not dictate how you write automation or manage inventory; instead, it acts as a secure bridge that lets engineers publish existing scripts from Git as consumable APIs.

- Language Flexibility: If your team exclusively uses Ansible playbooks, AAP provides deep, native features tailored to Ansible. However, if your network engineers prefer Python and Nornir while your server team uses Ansible and Bash, Kriten lets you run all of them side-by-side under one unified authentication and RBAC system.

- Relationship Between the Two: They are not strictly mutually exclusive. Because Kriten runs any containerized tool, you can actually run Ansible playbooks inside Kriten by using an Ansible container image as your Kriten runner.

## Which One Fits Best?

- Choose Ansible Automation Platform if your organization is standardized on Ansible, already invests in Red Hat/OpenShift infrastructure, and wants enterprise vendor support, certified modules, and built-in inventory management.

- Choose Kriten if you want a free, lightweight, Kubernetes-native way to expose multi-language scripts (like Python, Nornir, or Ansible) as self-service APIs without paying per-node licensing fees.

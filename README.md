# Marketing Ops Workflows (n8n + Make)

This repo is a small collection of automation blueprints I built to support marketing execution.

Most files here are exported workflow JSONs from n8n or Make. They are meant as reference examples for how I approach marketing operations: clear inputs, repeatable steps, light QA, and measurable outputs.

## What you will find here

- Workflow JSON exports (importable into n8n, and in some cases Make)
- Systems focused on content production, repurposing, and distribution
- Practical automations that reduce manual handoffs and speed up shipping

## Tooling

- n8n
- Make (Integromat)
- Typical integrations depend on the workflow, for example social platforms, CMS, docs, and AI providers

## How to use

1. Download the `.json` file you want.
2. Import it into your automation tool:
   - n8n: Workflow > Import from File
   - Make: Scenario import (only if the JSON is a Make export)
3. Review every node/module before running.
4. Replace credentials, endpoints, and IDs with your own.
5. Run a test with dummy content first.

## Important notes

- These workflows are shared without private client data.
- You should expect to reconfigure integrations and variables.
- Treat this as a starting point, not a one click deploy.

## Workflows in this repo

### AI Content Generator
Generates draft content based on a prompt or input source and prepares it for review or distribution.

File:
- `AI Content Generator.json`

### AI Parasite SEO System (Medium)
A system aimed at turning a topic into a Medium post format with an SEO oriented structure and publishing flow.

File:
- `AI Parasite SEO System (Medium) (1).json`

### Cross-platform content syndication
Takes a single content input and syndicates it across multiple platforms with platform specific formatting.

File:
- `Content Syndication onto Twitter, Facebook, Instagram, LinkedIn, and Medium.json`

### YouTube to blog post generator
Turns a YouTube input into a blog style article draft, usually with sections, headline options, and basic on page structure.

File:
- `YouTube to Blog Post Generator (1) (1).json`

### Weekly posting blueprint
A repeatable weekly publishing workflow, built to reduce the overhead of staying consistent.

File:
- `weekly-posting-json-blueprint.json`

## Why I built these

I like building simple systems that keep marketing execution moving, especially in async teams:
- fewer manual steps
- fewer follow ups
- clearer ownership
- faster iteration cycles

## Contact

Vinicius Leao  
LinkedIn: https://www.linkedin.com/in/vinileao/

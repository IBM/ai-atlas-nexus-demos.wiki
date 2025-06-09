## GAF Guard

An agentic AI framework that can effectively detect and manage risks associated with LLMs for a given use-case. The framework leverages agents to identify risks tailored to a specific use-case, generate drift and risk monitors using pre-deployment risk assessment, and establish real-time monitoring functions for LLMs post deployment. It provides a comprehensive risk management framework that addresses the unique requirements of each LLM application for a given use-case.

[[images/gaf-guard-architecture.png]]

The GAF Guard workflow above utilizes an orchestrator-worker model, where the orchestrator breaks down a task and assigns each sub-task to different worker agents. It supports scalable multi-agent systems, with each agent assigned a specific task. There is one orchestrator agent and five worker agents - Risk Generation, Human in the Loop (HITL), Stream, Risk Assessment, and Drift Monitoring. The orchestrator is responsible for delegating tasks to these worker agents, managing data serialization and memory persistence, aggregating the results, and sending them to the caller.
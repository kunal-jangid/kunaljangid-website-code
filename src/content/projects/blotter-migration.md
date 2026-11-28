---
title: Proprietary Blotter Migration to AG-Grid & S&P Market Feed
subtitle: 04 // Enterprise System // Financial UI & Ingestion Pipelines
tags:
  - AG-Grid
  - Spring Boot
  - Market Data
  - Kafka
  - Performance Optimization
friction: The platform suffered from rendering bottlenecks during peak trading sessions due to an unmaintained internal blotter, while market data ingestion feeds frequently failed under brittle entity relationships.
fix: Decommissioned the legacy blotter, migrating 5-7 core application screens to a standardized AG-Grid architecture with custom cell renderers and persistent state. Re-architected a broken S&P market data ingestion pipeline with strict entity dependency mapping (Company → Security → Trading Item).
payoff: Unlocked advanced multi-sort and fuzzy-search for clearing firms while guaranteeing resilient market data ingestion into post-trade workflows.
order: 7
---

Decommissioned legacy blotters for AG-Grid across clearing screens and re-architected S&P market data ingestion pipelines.

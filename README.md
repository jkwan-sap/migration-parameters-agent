# Migration Parameters Agent

A Claude Code skill that answers ABAP parameter questions using the GCO Agentic AI Hub.

## Usage

Trigger with `/MPA:` followed by your question:

```
/MPA: My customer wants to set icm/min_threads to 200. Is it allowed?
```

## Documents

The skill sources data from the following documents in the ECS Wiki:

- ABAP Non-Security Parameters
- ABAP Security Parameters

## Known Issues

The skill cannot source data from **Other Known ABAP Parameters: LLD Support**. Queries for parameters only found in that document will return no result.

## Requirements

The **GCO Agentic AI Hub** connector must be active (`https://gco.ai.for.sap/mcp`).

## Author

Jonathan Kwan — PCO Technical Excellence Center

# Restrict initial orchestration data

Limit initial orchestration to approved non-sensitive personal, lab, public, and project information from explicitly approved sources per task or profile. Exclude secrets, credentials, and unclassified information pending review. Require a separate security assessment before admitting sensitive or client data, because provider residency and profile-level credential isolation are not guaranteed.

The human owner accepts the model provider's global inference regions, so prompts may be processed outside the US and EU with no residency guarantee. That is acceptable only within this **data boundary**. Revisit it before admitting sensitive or client data, or before changing the model or provider.

Source: tracker decisions DEC-02 and DEC-14.

# mukoj-recurrence-id design notes

These design notes explain why mukoj-recurrence-id keeps its recurrence id report sorted, small and free of runtime dependencies.

Goal: recurrence id for calendar files. Non-goals: anything beyond that.

- Results sorted before printing.
- Works offline; nothing to install.
- Exceptions to a recurrence are stored as separate RECURRENCE-ID events, so this case is handled explicitly.

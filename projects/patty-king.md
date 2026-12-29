[← Bon Andre Opina](../README.md) &nbsp; · &nbsp; [Patty King source](https://github.com/Boniqx/patty-king)

# Patty King

**Restaurant ordering and reservations** · Next.js, React, TypeScript, GSAP, PostgreSQL

I built a fictional burger restaurant where guests can explore the ingredients, choose a burger and carry it straight into a table reservation. The guest can change quantities or add drinks before confirming. Staff see the booking and the kitchen order on one board.

### How I prevent overlapping reservations

Each 90-minute booking takes three consecutive half-hour slots. A table reserved at noon occupies the slots starting at noon, 12:30 and 1:00. A second request for the same table at 1:00 overlaps the last slot.

The database protects each table and slot with a unique key. The server saves all three slots in one transaction, so a conflict leaves no partial booking. The guest can pick another table without losing the preorder.

### After the booking

Staff can seat or cancel a party, then track the order through preparation and service. Completing or canceling the visit frees the table.

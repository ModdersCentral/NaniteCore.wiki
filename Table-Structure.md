v1.0.0.0 Table Scheme (TBD - To Be Decided)

| Data Name    | Type   | Hex         | Text | Notes                                                     |
|--------------|--------|-------------|------|-----------------------------------------------------------|
| Magic        | N/A    | 4E 43 4E 44 | NCND | To check if valid file                                    |
| Version      | Uint32 | 01 00 00 00 | n/a  | For Backwards/Future Compatibility                        |
| Column Count | Uint16 | 00 00       | n/a  | For Quick loading Columns, and, calculating header height |

v1.0.0.0 Reserved Column name(s)

deleted - Checks if column has been deleted (so that the TotalRows Query works)
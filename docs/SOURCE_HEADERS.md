# Set up a source file

1. Add these lines with the language's comment prefix. Place them after any
   shebang. Preserve the year on existing notices.

   ```text
   Copyright 2026 PackDB Contributors
   Licensed under the Apache License, Version 2.0
   ```

2. For generated or third-party source requiring an exception, add its path,
   provenance and reason to `scripts/source_header_exceptions.txt`, separated
   by tabs.
3. Stage new files and run `python scripts/check_source_headers.py` from the
   repository root.

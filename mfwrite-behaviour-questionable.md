At midi file write, xeq attempts to extract the track count from the Track Name field, assuming it is all numeric (sq.c:321;squtt_checksymbol()). As all track names in the example file kanon.mid are "Track-1", writing fails.

While reading, the track count is derived from the channel. It is not certain this is ok to do, but for consistency, it seems best to make writing do the same.

Addendum:
Found that the default track name while writing is "1-track", used when no name is provided. But midi-file specs do not mandate a numeric prefix, so now the behaviour is almost a mirror of reading, making the output file equal to the input file. Tested the result with Rosegarden.

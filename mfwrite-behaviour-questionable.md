At midi file write, xeq attempts to extract the track count from the Track Name field, assuming it is all numeric (sq.c:321;squtt_checksymbol()). As all track names in the example file kanon.mid are "Track-1", writing fails.

While reading, the track count is derived from the channel. It is not certain this is ok to do, but for consistency, it seems best to make writing do the same.

This is the minimal test patch:

    [mfread mf/kanon.mid -track(
     |
    [xeq x]


This is the trace:

    `65535 extra bytes of midifile header -- skipped`
    ``mf/kanon.mid' is not a valid midifile`
    `*** Error in `./pd': double free or corruption (!prev): 0x00000000024f5a60 ***`
    `======= Backtrace: =========`
    `/lib/x86_64-linux-gnu/libc.so.6(+0x77725)[0x7f83ac517725]`
    `/lib/x86_64-linux-gnu/libc.so.6(+0x7ff4a)[0x7f83ac51ff4a]`
    `/lib/x86_64-linux-gnu/libc.so.6(cfree+0x4c)[0x7f83ac523abc]`
    `/lib/x86_64-linux-gnu/libc.so.6(fclose+0x103)[0x7f83ac50d313]`
    `/home/fjkraan/pd-externals/xeq/xeq.pd_linux(mifi_read_end+0x12)[0x7f83a8f96672]`
    `/home/fjkraan/pd-externals/xeq/xeq.pd_linux(mfbb_read+0x1cd)[0x7f83a8f99ca2]`
    `/home/fjkraan/pd-externals/xeq/xeq.pd_linux(+0x8cd7)[0x7f83a8f8bcd7]`
    `./pd(outlet_anything+0x4a)[0x4777fa]`
    ...


The double free is probably caused because the .mid file is considered 
invalid and the file pointers are freed multiple times (in bifi.c and mifi.c). 
Removing the mifi.c:337; bifi_free(bp) results changes the crash in a 
"Segmentation fault (core dumped)".

Call tree:

    xeq_mfread
      mfbb_read
        squtt_make
        mfbb_make_stream
        mifi_read_start
          bifi_new
          bifi_read_start      (read header)
          bifi_error_report
          mifi_fix_header *
          bifi_swap4
          mifi_stream_reset
          mifi_stream_new
          mifi_stream_free
        mfbb_read_pass1
          mifi_read_analyse
            mifi_read_event
              mifi_read_start_track
                mifi_fix_track_header *
                bifi_swap4
              mifi_readvarlen
              mifi_getbyte
                mifi_earlyeof
            squax_add
            mifi_printmeta
        mifi_read_restart
          mifi_stream_reset
            sq_msecs2ticks
        mfbb_read_pass2
          mifi_read_doit
            squiter_seekhook
            squiter_setevehook
            squiter_settimhook
            squiter_settarhook
            mifi_read_event
        squmpi_sort
        mfbb_merge_tracks
        sq_fold_time
          squiter_seekhook
          squiter_gettimhook
          squiter_settimhook
          sq_ticks2msecs
        mifi_read_end
          mifi_stream_free
      xeq_rewind
        xeqit_rewind
      hyphen_forallfriends
        dict_forall


In mfbb.c:mfbb_read():484 mifi_read_end and mifi_stream_free is called. 
mifi_read_end also calls mifi_stream_free

Found the code defined a struct for the midi file header in one part (midi.c) and treat it as a char* buffer in another part (bifi.c) to copy some bytes to it using fread(). This will not work. The midi file functionality is seriously broken here.

To keep the original code in tact as much as possible, two fix-functions were added which convert the file fragment buffer to the intended struct. This fixes reading the file header struct and all track structs. The mid file writing is untouched, and will produce invalid mid files if any. Fixing this can wait until the xeq suite overall working and is worth it.
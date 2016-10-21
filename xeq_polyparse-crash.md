xeq_polyparse crashes on certain argument sets. The proper set is "t_symbol *seqname, t_symbol *refname,        t_floatarg f". "seqname" is a sequence, a list of notes to play. A "refname" is a set of directives on how to handle the sequence of notes. "f" is internally referred to as tablesize.

This is the call graph:

	xeq_polyparse_new
	  xeq_derived_new
	    hyphen_new
	      hyphen_initialize
		dict_value
		dict_key
	    xeq_derived_embed
	      hyphen_attach
		hyphen_detach
		  dict_forall
		  dict_unbind
		dict_key
		dict_bind
		dict_forall
	      hyphen_multiderive
		hyphen_basetable_init
	      hyphen_detach
		dict_forall
		dict_unbind
	      hyphen_attach
		hyphen_detach
		  dict_forall
		  dict_unbind
	      xeq_newbase
		xeq_window_bind
		xeq_noteons_clear
		xeq_setbinbuf
		xeqit_sethooks
		xeqit_rewind
		  xeqlocator_reset
		  xeqlocator_hide
	    xeq_derived_hostify
	      hyphen_multiderive
		hyphen_basetable_init  <<<< it segfaults here when tablesize > 1
	      hyphen_initialize
		dict_value
		dict_key
	      hyphen_attach
		hyphen_detach
		  dict_forall
		  dict_unbind
	      xeq_newbase
		xeq_window_bind
		xeq_noteons_clear
		xeq_setbinbuf
		xeqit_sethooks
		xeqit_rewind
		  xeqlocator_reset
		  xeqlocator_hide
	      hyphen_forallfriends
		dict_forall
	  xeqit_sethooks
	  xeqit_sethooks
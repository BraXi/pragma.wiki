## Required globals and entity fields
Server programs must begin with inclusion of `../inc/pragma_structs_server.qc` in `progs_src/server/progs.src` which defines all the necessary **global** variables and **entity** fields required by engine code. Everything else must be defined after it.

These are refeered as either `sv_globalbvars_t` or `sv_entvars_t` and are defined in pragma's C code `src/script/progdefs_server.h`. Their definition and order can only be changed in custom compilations of engine.

Server programs will refuse to load if definitions below don't match engine's version.

`(FIXME This page is chaotic and not complete)`

***
## Globals
	// sv_globalvars_t
	entity 		worldspawn; // the world entity (the NULL entity returned by findradius() and find() builtins)
	entity		self; // the entity program is currently executing on
	entity		other; // the other entity, could be blocker, the entity we're touching, attacker and so on

	float		g_time; // current game's time
	float		g_frameNum; // current game's frame
	float		g_frameTime; // equal to 0.1
	float		g_intermissionTime;

	vector		v_forward, v_up, v_right; // three pointing vectors set by makevectors()

	// the following are set by trace() function
	float		trace_allsolid, trace_startsolid, trace_fraction, trace_plane_dist;
	vector		trace_endpos, trace_plane_normal;
	entity		trace_ent;
	float		trace_contents;
	string		trace_surface_name;
	float		trace_surface_flags, trace_surface_value;

	void()		main;
	void()		StartFrame;
	void()		EndFrame;

	void() 		ClientBeginServerFrame;
	void() 		ClientEndServerFrame;
	void() 		ClientThink;
	void() 		ClientBegin;
	float()		ClientConnect;
	void()		ClientDisconnect;
	float()		ClientCommand;


***
## Entity fields
	// these are copied to entity_state_t
	.vector		origin, old_origin;
	.vector		angles;
	
	.float		modelindex;		// setmodel() sets these 4
	.float		modelindex2;
	.float		modelindex3;
	.float		modelindex4;
	
	.float		animFrame;		// current keyframe
	.float		modelTexNum;	// model's 'skin'

	.float		effects;
	.float		renderfx;

	.float		ps_solid;		// playerstate solid
	.float		sound;			// looping sound
	.float		event;			// EV_FOOTSTEP etc
	// <<<<

	.string			classname;	// for spawn functions 
	.string			model;		// setmodel() sets this

	// physics
	.float			solid;		// SOLID_NOT etc
	.float			movetype;	// MOVETYPE_NONE etc
	.float			gravity;	// [0-1.0]
	.float			clipmask;	
	.vector			size;		// DON'T CHANGE!
	.entity			owner;		// DON'T CHANGE!
	.entity			chain;		// DON'T CHANGE!

	.vector			mins, maxs; //setsize() sets this
	.vector			absmin, absmax; // DON'T CHANGE!

	.vector			velocity;	// velocity is added to origin
	.vector			avelocity;	// angular velocity

	.void()			blocked;	// void()
	.void( float pd, float pn, float sf ) touch;	// void(float planeDist, vector planeNormal, float surfaceFlags)

	// general
	.float			svflags;	// SVF_* flags
	.float			flags;		// FL_* flags

	.float			nextthink;	// time to run think function
	.void()			think;		// void()
	.void()			prethink;	// void()

	// fixme: rename these two to liquid**?
	.float			watertype;	// CONTENTS_WATER etc
	.float			waterlevel;	// 0 not in water, 1 touching water (players only: 2 halfway in water, 3 head under water)

	.float			health;
	.float			team;

	// client fields
	.vector			v_angle;	
	.float			viewheight;
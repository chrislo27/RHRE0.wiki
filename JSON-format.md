The game saves its remixes in plain text, in JSON markup.

There are two outer fields: musicStartTime (beat of when the music starts) and the bpm. Then the tracks comes next, an array of track objects which have their number (zero-indexed) and the SFX list. It's pretty self-explanatory.

Extra fields will be ignored. Missing fields will throw an error.

````
{
musicStartTime: 0
bpm: 120
tracks: [
	{
		number: 0
		sfxs: [
			{
				beat: 0
				cue: blueBirds_peckyourbeak1
				duration: 0.5
			}
			{
				beat: 0.5
				cue: blueBirds_peckyourbeak2
				duration: 0.5
			}
			{
				beat: 1
				cue: blueBirds_peckyourbeak3
				duration: 0.5
			}
			{
				beat: 2
				cue: blueBirds_peck
				duration: 0.5
			}
			{
				beat: 2.5
				cue: blueBirds_peck
				duration: 0.5
			}
			{
				beat: 3
				cue: blueBirds_peck
				duration: 0.5
			}
		]
	}
	{
		number: 1
		sfxs: []
	}
	{
		number: 2
		sfxs: []
	}
	{
		number: 3
		sfxs: []
	}
	{
		number: 4
		sfxs: []
	}
]
}
````
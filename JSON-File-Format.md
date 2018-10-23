Eva-TTS use the following JSON file format to store the timings of animations. 

`{`
	`"Name": "This is EVA",`
	`"Text": "This is EVA",`
	`"PhonemeArray": [`
		`{`
			`"Phoneme": "_",`
			`"Duration": 0.06`
		`},`
                `{`
			`"Phoneme": "DH",`
			`"Duration": 0.041`
		`},`
		`{`
			`"Phoneme": "IH",`
			`"Duration": 0.030`
		`}...`
        `]`
	`"Asset": "SoundWave'/Game/This_is_Eva.This_is_Eva'"`
`}`

The phonemes exist as an array that appears in addition to the text of the file. The minimum timing for a phoneme is 0.02 of a second. The sound file asset that will be used is displayed in the Asset tag. 
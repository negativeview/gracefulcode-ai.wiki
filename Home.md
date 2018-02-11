Truth be told, I haven't fully used this yet, either. Here are my in-progress implementations of some of these Interfaces. There may be bugs, but it might help you figure out what I'm intending:

`public class QuenchThirstGoal implements Goal<CharacterState> {`
	`@Override`
	`public String getName() {`
		`return "Quench Thirst";`
	`}`

	`@Override`
	`public boolean isSatisfied(CharacterState state) {`
		`if (state.isThirsty) return false;`
		`return true;`
	`}`

	`@Override`
	`public int distance(CharacterState state) {`
		`if (state.isThirsty) return 1;`
		`return 0;`
	`}`
	
`}`
<script>
	import { resolve } from '$app/paths';
</script>

<main>
	<div class="hero">
		<h1>Holding Space Series</h1>
	</div>

	<div class="page">
		<a href={resolve('/holding-space-short-series/apply')} class="button-link right">Register</a>

		<p>
			The <b>Holding Space Series</b> is a simple, accessible 5 or 10 week programme for people who want
			to build their skills and confidence in facilitation, or develop an ongoing reflective practice
			to keep developing their approach.
		</p>
		<p>
			Each session you’ll be guided through an exercise, experience it together as a group, and then
			reflect on how it can be adapted and applied in your own context. You’ll also get a chance to
			experience other people’s facilitation styles, and to explore shared challenges with people
			holding space in different contexts.
		</p>

		<p>We currently have two series for you choose from:</p>

		<h2>Building confidence in facilitation</h2>
		<b> (Fridays from 12th Feb - 12th March at 10-12 GMT)</b>
		<p>
			This series is for people who may or may not hold space regularly but know they currently feel
			underequipped, unsure or anxious when facilitating others. The programme will give you space
			to explore the different layers of facilitation: from how you structure a workshop, to how you
			show up as a facilitator, to how you respond when particular dynamics arrive in the space.
		</p>
		<p>	
			We’ll practice a variety of facilitation methods that you can add to your toolkit, and help
			you build shared understanding alongside others who face similar challenges. By the end of the
			series, you will have more understanding of your facilitation style and some clear strategies
			you can use to feel more confident when in the role of facilitator.
		</p>
		<p>
			Across the 5 weeks we will explore the following topics but we will adapt to respond to the
			cohorts needs and experiences:
		</p>
		<ul>
			<li>Preparing the space</li>
			<li>You as a facilitator</li>
			<li>Navigating different dynamics and supporting divergent thinking</li>
			<li>Building shared understanding</li>
			<li>Making commitments</li>
		</ul>
<a href={resolve('/holding-space-short-series/apply')} class="button-link">Register</a>

		<h2>Developing your reflective practice</h2>
		<b>(Tuesdays from 19th Jan - 23rd March - 10-11am GMT)</b>
		<p>
			This series is for people who are holding space regularly but want a chance to deepen their
			practices alongside others and ask more nuanced questions about who they are as a facilitator.
			We’ll explore intentions, identity, power, conflict and complex dynamics through a set of
			exercises that you can reuse and revisit in other spaces. We’ll also practice check-ins and
			warm ups that help you to deepen your understanding of what is present for you as someone
			holding space for others and build capacity and strategies to respond to your own needs.
		</p>
		<p>
			Each week will likely have a core exercise or topic as follows, but we will adapt the plan
			based on what arises within the cohort:
		</p>
		<ul>
			<li>Setting intentions</li>
			<li>Shared containers</li>
			<li>Deep listening</li>
			<li>Positionality and power</li>
			<li>Troika consulting</li>
			<li>Navigating conflict</li>
			<li>Wicked questions</li>
			<li>1-2-4-all</li>
			<li>Min specs</li>
			<li>Making embodied commitments</li>
		</ul>
<a href={resolve('/holding-space-short-series/apply')} class="button-link">Register</a>
		<h2>Commitment and cost</h2>

		<p>
			You’re welcome to join individual sessions, but those who attend regularly often find the
			experience more rewarding as relationships and learning deepen across the group.
		</p>
		<p>
			We’ve always committed to making this programme as accessible as possible. We have three
			pricing tiers to reflect this, but we also continue to make free spaces available to those who
			need it - just let us know when you sign up.
		</p>
<p></p>
		<ul>
			<li>Self-funded: £100</li>
			<li>Organisation-funded: £200</li>
			<li>
				Solidarity: £300 (our facilitators currently run this programme on relatively low day rates
				in order to make free spaces available - by opting for this price you will be supporting us
				to continue to do this)
			</li>
		</ul>
		<p>
			This series can stand alone as a practical introduction, or act as a stepping stone into the
			more in-depth <b>Holding Space for Change</b> programme — where you’ll deepen your practice over
			a longer, cohort-based journey.
		</p>

		<a href={resolve('/holding-space-short-series/apply')} class="button-link">Register</a>

		<p class="highlight">
			“Participating in the Holding Space programme was an enriching and collaborative experience. I
			felt encouraged to show up as my whole self when taking on the facilitating role, and I loved
			that we tried out techniques in real time each week. Since finishing the course, I have used
			many of these new tools in my facilitation work - most recently creating and running a
			visioning session for my co-op. I felt more confident in holding space in this way, and it was
			a lot of fun trying out different activities with the group. The techniques that Ray taught
			unlocked creativity and enthusiasm in the team, and together we came up with a strong set of
			shared values to centre in our work.” - Jade, Catalyst Collective
		</p>
	</div>
</main>

<style>
	.hero {
		align-items: center;
		background-image: url('$lib/assets/short.webp');
		background-position: center;
		background-repeat: no-repeat;
		background-size: contain;
		display: flex;
		font-size: 3rem;
		height: 14rem;
		justify-content: center;
		width: 100%;
	}

	p + p {
		margin-top: 1rem;
	}

	ul {
		list-style: disc;
		list-style-position: inside;
		margin-bottom: 1rem;
	}

	h2 {
		font-size: 1.3rem;
		margin-top: 2rem;
	}

	.page {
		display: flex;
		flex-direction: column;
	}

	.button-link {
		align-self: center;
		background-color: var(--pink);
		border-radius: 4px;
		color: var(--text);
		display: inline-block;
		font-size: 1.2rem;
		margin-top: 2rem;
		outline: 2px solid transparent;
		padding: 0.5rem 1rem;
		text-decoration: none;
	}

	.button-link.right {
		align-self: flex-end;
		margin-top: 0;
		margin-bottom: 1rem;
	}

	.button-link:hover {
		outline: 2px solid var(--orange-light);
	}

	.highlight {
		background-color: var(--orange-light);
		border-radius: 1rem;
		margin: 1rem 0;
		padding: 1rem;
	}
</style>

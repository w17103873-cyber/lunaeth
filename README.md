 <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Lunæth | The Language of Silverleaf</title>

    <style>
        @import url('https://fonts.googleapis.com/css2?family=Cinzel:wght@400;500;600;700&family=Quicksand:wght@400;500;600&display=swap');

        :root {
            --background: #090d1c;
            --panel: #111a30;
            --gold: #d6bd79;
            --text: #e8e5dc;
            --muted: #a4a8ba;
            --border: #343c55;
        }

        * {
            box-sizing: border-box;
        }

        body {
            margin: 0;
            background: var(--background);
            color: var(--text);
            font-family: 'Quicksand', sans-serif;
            line-height: 1.7;
        }

        header {
            text-align: center;
            padding: 90px 20px 70px;
            background:
                linear-gradient(rgba(7, 11, 25, 0.65), rgba(7, 11, 25, 0.95)),
                url('https://images.unsplash.com/photo-1534796636912-3b95b3ab5986');
            background-size: cover;
            background-position: center;
            border-bottom: 1px solid var(--border);
        }

        header h1 {
            font-family: 'Cinzel', serif;
            font-size: clamp(42px, 8vw, 75px);
            color: var(--gold);
            margin: 0;
            letter-spacing: 8px;
        }

        header .subtitle {
            color: #d8d1bd;
            font-size: 15px;
            letter-spacing: 4px;
            text-transform: uppercase;
        }

        header p {
            max-width: 550px;
            margin: 25px auto 0;
            color: var(--muted);
        }

        nav {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 12px;
            padding: 18px;
            background: #0e1527;
            border-bottom: 1px solid var(--border);
            position: sticky;
            top: 0;
            z-index: 10;
        }

        nav a {
            color: var(--gold);
            text-decoration: none;
            padding: 7px 13px;
            font-size: 13px;
        }

        nav a:hover {
            color: white;
        }

        main {
            max-width: 1000px;
            margin: auto;
            padding: 30px 20px;
        }

        section {
            margin: 45px 0;
            padding: 28px;
            background: var(--panel);
            border: 1px solid var(--border);
            border-radius: 12px;
        }

        h2 {
            font-family: 'Cinzel', serif;
            color: var(--gold);
            font-size: 25px;
            border-bottom: 1px solid var(--border);
            padding-bottom: 12px;
        }

        h3 {
            color: #d9c99c;
            font-family: 'Cinzel', serif;
        }

        .intro {
            font-size: 17px;
        }

        .note {
            color: var(--muted);
            font-style: italic;
        }

        table {
            width: 100%;
            border-collapse: collapse;
            margin-top: 15px;
        }

        th, td {
            text-align: left;
            padding: 11px;
            border-bottom: 1px solid var(--border);
        }

        th {
            color: var(--gold);
            font-family: 'Cinzel', serif;
        }

        tr:hover {
            background: #19233b;
        }

        .alphabet {
            font-size: 22px;
            color: var(--gold);
            letter-spacing: 5px;
            word-break: break-word;
        }

        .word {
            color: var(--gold);
            font-weight: bold;
        }

        .comment {
            background: #0b1222;
            border: 1px solid var(--border);
            border-radius: 8px;
            padding: 15px;
            margin: 15px 0;
        }

        input, textarea {
            width: 100%;
            padding: 12px;
            margin: 8px 0 15px;
            border: 1px solid var(--border);
            border-radius: 6px;
            background: #080e1c;
            color: white;
            font-family: 'Quicksand', sans-serif;
        }

        textarea {
            min-height: 110px;
            resize: vertical;
        }

        button {
            background: var(--gold);
            color: #101525;
            border: none;
            padding: 12px 25px;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
        }

        button:hover {
            background: #f0d99b;
        }

        .warning {
            font-size: 13px;
            color: var(--muted);
        }

        footer {
            text-align: center;
            padding: 45px 20px;
            border-top: 1px solid var(--border);
            color: var(--muted);
            background: #070b16;
        }

        footer strong {
            color: var(--gold);
        }

        @media (max-width: 600px) {
            section {
                padding: 18px;
            }

            nav {
                position: static;
            }

            th, td {
                padding: 8px;
                font-size: 13px;
            }
        }
    </style>
</head>

<body>

<header>
    <h1>Lunæth</h1>
    <div class="subtitle">The Language of Silverleaf</div>

    <p>
        Lunæth is a language I made up!
        Hi, I'm Vix. I made up a language and this is where I keep it.
        English isn't my first language, so please excuse any mistakes.
        I'm still learning!
    </p>
</header>

<nav>
    <a href="#about">About</a>
    <a href="#alphabet">Alphabet</a>
    <a href="#pronouns">Pronouns</a>
    <a href="#vocabulary">Vocabulary</a>
    <a href="#grammar">Grammar</a>
    <a href="#numbers">Numbers</a>
    <a href="#comments">Comments</a>
</nav>

<main>

    <section id="about">
        <h2>🌙 About Lunæth</h2>

        <p class="intro">
            Lunæth is a fictional language created by me, Vix,
            for my fictional kingdom called Silverleaf.
        </p>

        <p>
            This website is my personal dictionary and a place
            where I keep the words, grammar rules, expressions
            and other things related to Lunæth.
        </p>

        <p>
            The language is still a work in progress.
            New words and rules will be added over time!
        </p>

        <p class="note">
            Please remember that this is a fictional language.
            Some words may change as I develop it.
        </p>
    </section>

    <section id="alphabet">
        <h2>✦ The Alphabet</h2>

        <p>
            The Lunæth alphabet:
        </p>

        <p class="alphabet">
            A B D E F G H I J K L M N O P R S T U Y Æ Z Ö Ä Å Ó Œ
        </p>

        <p>
            Some letters have special sounds.
            More pronunciation information will be added later.
        </p>

        <p><strong>Au</strong> = Ow!</p>
    </section>

    <section id="pronouns">
        <h2>✦ Pronouns & Possessives</h2>

        <h3>Pronouns</h3>

        <table>
            <tr><th>Lunæth</th><th>English</th></tr>
            <tr><td>Mi</td><td>I</td></tr>
            <tr><td>Ti</td><td>You</td></tr>
            <tr><td>Sa</td><td>He / She / It</td></tr>
            <tr><td>Min</td><td>We</td></tr>
            <tr><td>Tin</td><td>You (plural)</td></tr>
            <tr><td>San</td><td>They</td></tr>
        </table>

        <h3>Possessives</h3>

        <table>
            <tr><th>Lunæth</th><th>English</th></tr>
            <tr><td>Mi</td><td>My</td></tr>
            <tr><td>Ale</td><td>Your</td></tr>
            <tr><td>Sa</td><td>His / Her / Its</td></tr>
            <tr><td>Min</td><td>Our</td></tr>
            <tr><td>Tin</td><td>Your (plural)</td></tr>
            <tr><td>San</td><td>Their</td></tr>
        </table>

        <p>
            <strong>Important:</strong> Possessives come after nouns.
        </p>

        <p class="word">Heim mi</p>
        <p>My home.</p>
    </section>

    <section id="vocabulary">
        <h2>✦ Vocabulary</h2>

        <h3>Nature</h3>

        <table>
            <tr><th>Lunæth</th><th>English</th></tr>
            <tr><td>Lun</td><td>Moon</td></tr>
            <tr><td>Stjar</td><td>Star</td></tr>
            <tr><td>Sol</td><td>Sun</td></tr>
            <tr><td>Vatr</td><td>Water</td></tr>
            <tr><td>Fyra</td><td>Fire</td></tr>
            <tr><td>Vetr</td><td>Earth</td></tr>
            <tr><td>Vira</td><td>Wind</td></tr>
            <tr><td>Skog</td><td>Forest</td></tr>
            <tr><td>Blom</td><td>Flower</td></tr>
            <tr><td>Fugl</td><td>Bird</td></tr>
            <tr><td>Ulv</td><td>Wolf</td></tr>
        </table>

        <h3>Animals & Creatures</h3>

        <table>
            <tr><th>Lunæth</th><th>English</th></tr>
            <tr><td>Drak</td><td>Dragon</td></tr>
            <tr><td>Miza</td><td>Cat</td></tr>
        </table>

        <h3>Everyday words</h3>

        <table>
            <tr><th>Lunæth</th><th>English</th></tr>
            <tr><td>Heim</td><td>Home</td></tr>
            <tr><td>Natt</td><td>Night</td></tr>
            <tr><td>Day</td><td>Day</td></tr>
            <tr><td>Ljus</td><td>Light / Bright</td></tr>
            <tr><td>Rör</td><td>Move / Touch</td></tr>
            <tr><td>Smak</td><td>Taste</td></tr>
            <tr><td>Vän</td><td>Friend</td></tr>
            <tr><td>Fiende</td><td>Enemy</td></tr>
        </table>

        <h3>Verbs</h3>

        <table>
            <tr><th>Lunæth</th><th>English</th></tr>
            <tr><td>Vey</td><td>To see</td></tr>
            <tr><td>Ami</td><td>To love</td></tr>
            <tr><td>Runa</td><td>To live / Reside</td></tr>
            <tr><td>Tal</td><td>To speak</td></tr>
            <tr><td>Min</td><td>To want</td></tr>
            <tr><td>Fen</td><td>To go</td></tr>
            <tr><td>Sova</td><td>To see</td></tr>
            <tr><td>Driv</td><td>To drive / Chase</td></tr>
            <tr><td>Dräp</td><td>To kill</td></tr>
            <tr><td>Vira</td><td>To show</td></tr>
            <tr><td>Jaga</td><td>To hunt</td></tr>
            <tr><td>Dö</td><td>To die</td></tr>
            <tr><td>Lev</td><td>To live</td></tr>
        </table>

        <h3>Colours</h3>

        <table>
            <tr><th>Lunæth</th><th>English</th></tr>
            <tr><td>Röd</td><td>Red</td></tr>
            <tr><td>Blo</td><td>Blue</td></tr>
            <tr><td>Grön</td><td>Green</td></tr>
            <tr><td>Gul</td><td>Yellow</td></tr>
            <tr><td>Svart</td><td>Black</td></tr>
            <tr><td>Hvit</td><td>White</td></tr>
            <tr><td>Grå</td><td>Grey</td></tr>
            <tr><td>Brun</td><td>Brown</td></tr>
            <tr><td>Purpur</td><td>Purple</td></tr>
            <tr><td>Silvir</td><td>Silver</td></tr>
            <tr><td>Góld</td><td>Gold</td></tr>
        </table>

        <h3>Adjectives</h3>

        <table>
            <tr><th>Lunæth</th><th>English</th></tr>
            <tr><td>Lyr</td><td>Beautiful</td></tr>
            <tr><td>Mór</td><td>Big</td></tr>
            <tr><td>Lit</td><td>Small</td></tr>
            <tr><td>Kald</td><td>Cold</td></tr>
            <tr><td>Varm</td><td>Warm</td></tr>
            <tr><td>Gœd</td><td>Good</td></tr>
            <tr><td>Ond</td><td>Bad / Evil</td></tr>
            <tr><td>Ung</td><td>Young</td></tr>
            <tr><td>Gammal</td><td>Old</td></tr>
            <tr><td>Sann</td><td>True</td></tr>
            <tr><td>Mörkr</td><td>Dark</td></tr>
        </table>

        <h3>Materials</h3>

        <table>
            <tr><th>Lunæth</th><th>English</th></tr>
            <tr><td>Jarn</td><td>Iron</td></tr>
            <tr><td>Stal</td><td>Steel</td></tr>
            <tr><td>Koppar</td><td>Copper</td></tr>
            <tr><td>Tenn</td><td>Tin</td></tr>
            <tr><td>Leed</td><td>Lead</td></tr>
            <tr><td>Brons</td><td>Bronze</td></tr>
            <tr><td>Sten</td><td>Stone</td></tr>
            <tr><td>Glas</td><td>Glass</td></tr>
            <tr><td>Tyg</td><td>Cloth</td></tr>
            <tr><td>Lãder</td><td>Leather</td></tr>
            <tr><td>Ben</td><td>Bone</td></tr>
            <tr><td>Lee</td><td>Clay</td></tr>
            <tr><td>Vax</td><td>Wax</td></tr>
            <tr><td>Fjäder</td><td>Feather</td></tr>
            <tr><td>Ull</td><td>Wool</td></tr>
        </table>
    </section>

    <section id="grammar">
        <h2>✦ Grammar</h2>

        <h3>Plural</h3>
        <p>Add <strong>-in</strong> to a noun to make it plural.</p>
        <p class="word">Drak → Drakin</p>
        <p>Dragon → Dragons</p>

        <h3>Past tense</h3>
        <p>Add <strong>-ta</strong>.</p>
        <p class="word">Vey → Veyta</p>
        <p>See → Saw</p>

        <h3>Future tense</h3>
        <p>Add <strong>-va</strong>.</p>
        <p class="word">Vey → Veyva</p>
        <p>See → Will see</p>

        <h3>Questions</h3>
        <p>Use <strong>Ka</strong> to make questions.</p>

        <h3>Negation</h3>
        <p><strong>Ne</strong> means no / not.</p>
    </section>

    <section id="numbers">
        <h2>✦ Numbers</h2>

        <table>
            <tr><th>Lunæth</th><th>Number</th></tr>
            <tr><td>Em</td><td>0</td></tr>
            <tr><td>En</td><td>1</td></tr>
            <tr><td>To</td><td>2</td></tr>
            <tr><td>Tri</td><td>3</td></tr>
            <tr><td>Fyr</td><td>4</td></tr>
            <tr><td>Fen</td><td>5</td></tr>
            <tr><td>Seh</td><td>6</td></tr>
            <tr><td>Sju</td><td>7</td></tr>
            <tr><td>Atf</td><td>8</td></tr>
            <tr><td>Ni</td><td>9</td></tr>
            <tr><td>Ti</td><td>10</td></tr>
            <tr><td>Hund</td><td>100</td></tr>
        </table>
    </section>

    <section id="curses">
        <h2>✦ Curses & Insults</h2>

        <table>
            <tr><th>Lunæth</th><th>English</th></tr>
            <tr><td>Fakk</td><td>Fuck</td></tr>
            <tr><td>Til</td><td>Bitch</td></tr>
            <tr><td>Hor</td><td>Whore</td></tr>
            <tr><td>Damm</td><td>Damn</td></tr>
            <tr><td>Hel</td><td>Hell</td></tr>
            <tr><td>Skit</td><td>Shit</td></tr>
            <tr><td>Dum</td><td>Stupid</td></tr>
            <tr><td>Idiot</td><td>Idiot</td></tr>
            <tr><td>Fan</td><td>Damn it</td></tr>
            <tr><td>Röv</td><td>Ass</td></tr>
            <tr><td>Satana</td><td>Satan / Bastard</td></tr>
        </table>

        <h3>Expressions</h3>

        <p><strong>Ti til!</strong> — You bitch!</p>
        <p><strong>Fakk!</strong> — Fuck!</p>
        <p><strong>Damm det!</strong> — Damn it!</p>
        <p><strong>Jävla skit!</strong> — Fucking shit!</p>
    </section>


	<section id="battle-cries">
    <h2>⚔️ Battle Cries & War Expressions</h2>

    <p>
        Some phrases used by soldiers, warriors and other inhabitants
        of Silverleaf. Because sometimes you just need to yell something
        dramatic before running into battle.
    </p>

    <table>
        <tr>
            <th>Lunæth</th>
            <th>English</th>
        </tr>

        <tr>
            <td>Giv san stal, gutin!</td>
            <td>Give 'em steel, lads!</td>
        </tr>

        <tr>
            <td>Driv san bak til Hel!</td>
            <td>Drive them back to hell!</td>
        </tr>

        <tr>
            <td>Giv san Hel!</td>
            <td>Give them hell!</td>
        </tr>

        <tr>
            <td>Låt san smak stal, gutin!</td>
            <td>Let them taste the steel, boys!</td>
        </tr>

        <tr>
            <td>Dräp san!</td>
            <td>Kill them!</td>
        </tr>

        <tr>
            <td>Fram!</td>
            <td>Forward!</td>
        </tr>

        <tr>
            <td>Vira san vad min skap!</td>
            <td>Show them what we're made of!</td>
        </tr>

        <tr>
            <td>Ne en steg bak!</td>
            <td>Not one step back!</td>
        </tr>
    </table>

    <h3>A little note from the creator</h3>

    <div class="comment">
        <p>
            Honestly, I don't even know why I made these.
            I was probably bored and decided that Silverleaf needed
            an army with dramatic battle cries.
        </p>

        <p>
            Anyway, enjoy screaming these at your enemies.
            (Please don't actually start a war.)
        </p>

        <p>
            — Vix
        </p>
    </div>

</section>

    <section id="comments">
        <h2>✦ Guestbook & Comments</h2>

        <p>
            Have a question about Lunæth?
            Found a mistake? Want to suggest a word?
            Leave a comment!
        </p>

        <form id="commentForm">
            <label for="username">Your name:</label>
            <input
                type="text"
                id="username"
                placeholder="Your name..."
                required
            >

            <label for="message">Your comment:</label>
            <textarea
                id="message"
                placeholder="Write something..."
                required
            ></textarea>

            <button type="submit">Post comment</button>
        </form>

        <div id="commentList"></div>

        <p class="warning">
            Note: This is a local demonstration.
            Comments are only saved in this browser on this device.
            They are not visible to other visitors.
            A shared comment section will require a database or
            a comment service.
        </p>
    </section>

</main>

<footer>
    <p>
        <strong>Made by Vix</strong>
    </p>

    <p>
        Silverleaf is Mine.<br>
        The language. The Kingdom. All of it.
    </p>

    <p>
        Wait for updates. 🌙
    </p>

    <p style="font-size: 12px;">
        © Vix — Lunæth
    </p>
</footer>

<script>
    const form = document.getElementById("commentForm");
    const commentList = document.getElementById("commentList");

    let comments = JSON.parse(
        localStorage.getItem("lunaethComments") || "[]"
    );

    function displayComments() {
        commentList.innerHTML = "";

        comments.forEach(comment => {
            const box = document.createElement("div");
            box.className = "comment";

            const name = document.createElement("strong");
            name.textContent = comment.name;

            const message = document.createElement("p");
            message.textContent = comment.message;

            box.appendChild(name);
            box.appendChild(message);

            commentList.appendChild(box);
        });
    }

    form.addEventListener("submit", function(event) {
        event.preventDefault();

        const name = document.getElementById("username").value.trim();
        const message = document.getElementById("message").value.trim();

        if (!name || !message) return;

        comments.push({
            name: name,
            message: message
        });

        localStorage.setItem(
"lunaethComments",
            JSON.stringify(comments)
        );

        displayComments();
        form.reset();
    });

    displayComments();
</script>

</body>
</html>

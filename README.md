
import React, { useEffect, useState } from "react";
import { createClient } from "@supabase/supabase-js";

const supabase = createClient(
  import.meta.env.VITE_SUPABASE_URL,
  import.meta.env.VITE_SUPABASE_ANON_KEY
);

export default function PlayZone() {
  const [tab, setTab] = useState("Home");
  const [user, setUser] = useState(null);
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [messages, setMessages] = useState([]);
  const [message, setMessage] = useState("");
  const [friendId, setFriendId] = useState("");

  useEffect(() => {
    supabase.auth.getUser().then(({ data }) => {
      setUser(data.user);
    });

    const { data: listener } =
      supabase.auth.onAuthStateChange((_event, session) => {
        setUser(session?.user ?? null);
      });

    return () => listener.subscription.unsubscribe();
  }, []);

  async function signUp() {
    const { error } = await supabase.auth.signUp({
      email,
      password
    });
    if (error) alert(error.message);
  }

  async function signIn() {
    const { error } = await supabase.auth.signInWithPassword({
      email,
      password
    });
    if (error) alert(error.message);
  }

  async function sendMessage() {
    if (!user || !friendId || !message.trim()) return;

    const { error } = await supabase.from("messages").insert({
      sender_id: user.id,
      receiver_id: friendId,
      content: message.trim()
    });

    if (error) alert(error.message);
    else setMessage("");
  }

  useEffect(() => {
    if (!user) return;

    const channel = supabase
      .channel("playzone-messages")
      .on(
        "postgres_changes",
        {
          event: "INSERT",
          schema: "public",
          table: "messages"
        },
        payload => {
          const m = payload.new;
          if (
            m.sender_id === user.id ||
            m.receiver_id === user.id
          ) {
            setMessages(old => [...old, m]);
          }
        }
      )
      .subscribe();

    return () => {
      supabase.removeChannel(channel);
    };
  }, [user]);

  const games = [
    { name: "Fortnite", url: "https://www.xbox.com/play" },
    { name: "Cloud Gaming", url: "https://play.geforcenow.com/" }
  ];

  const movies = [
    { name: "The Matrix", type: "Free or paid provider listing" },
    { name: "Spider-Man", type: "Free or paid provider listing" }
  ];

  if (!user) {
    return (
      <main>
        <h1>PLAYZONE</h1>
        <h2>Join the community</h2>
        <input
          placeholder="Email"
          value={email}
          onChange={e => setEmail(e.target.value)}
        />
        <input
          type="password"
          placeholder="Password"
          value={password}
          onChange={e => setPassword(e.target.value)}
        />
        <button onClick={signIn}>Log in</button>
        <button onClick={signUp}>Create account</button>
      </main>
    );
  }

  return (
    <main>
      <h1>PLAYZONE</h1>
      <p>Welcome to your entertainment world!</p>

      <nav>
        {["Home", "Games", "Movies", "Friends", "Chat"]
          .map(item => (
            <button key={item} onClick={() => setTab(item)}>
              {item}
            </button>
          ))}
      </nav>

      {tab === "Home" && <h2>Welcome to PlayZone</h2>}

      {tab === "Games" && games.map(game => (
        <p key={game.name}>
          {game.name}{" "}
          <a href={game.url} target="_blank" rel="noreferrer">
            Play
          </a>
        </p>
      ))}

      {tab === "Movies" && movies.map(movie => (
        <p key={movie.name}>
          {movie.name} — {movie.type}
        </p>
      ))}

      {tab === "Friends" && (
        <section>
          <h2>Find friends</h2>
          <p>Search for registered members by their user ID.</p>
        </section>
      )}

      {tab === "Chat" && (
        <section>
          <h2>Real-person chat</h2>
          <input
            placeholder="Friend's user ID"
            value={friendId}
            onChange={e => setFriendId(e.target.value)}
          />
          {messages.map((m, i) => (
            <p key={m.id || i}>{m.content}</p>
          ))}
          <input
            placeholder="Write a message..."
            value={message}
            onChange={e => setMessage(e.target.value)}
          />
          <button onClick={sendMessage}>Send</button>
        </section>
      )}

      <button onClick={() => supabase.auth.signOut()}>
        Log out
      </button>
    </main>
  );
}

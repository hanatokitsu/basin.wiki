# Notification Formatting Guidelines

Notifications consist of three main parts: title, subtitle, body.

```
Service                                   # Title
**Channel** playing **Game**              # Subtitle
Description text given by the channel.    # Body
*http://service.tv/channel*
```

- It is acceptable to format `**bold**` and `*itallic*` items for notification services that support text formatting; else, they should be plain text. 
- The "playing Game" portion of subtitles should only appear if there is a non-null value for Game. Channel should always have a value.
- Some notification services do not support a subtitle. (e.g. Pushbullet). In those cases, adding a newline should be used to seperate the subtitle from body when possible.
- Displaying the link should only be used in situations where the notification cannot be triggered to open a link, and when it makes sense to do so; terminal output would be an example of this.
- In situations where notifications need to be a single line, replace newlines with `|` pipes.


## Examples

> #### Twitch
> **dinnerbone** playing **Minecraft**  
> Making some butts!

---

> #### YouTube
> **ploshy**  
> Playing some dorksouls with Gambit.

---

> #### Azubu
> **Semebay** playing **Kerbal Space Program**  
> Setting fire to everything that is not a badger or a squid.  
> *http://www.azubu.tv/sems*

---

> ```
> hitbox
> Ausmerica playing Rocket League
> Mic broken. Eating lemons.
> http://www.hitbox.tv/ausmerica
> ```

---

> `Twitch | Food playing Creative | Julia-And-Jacques-Cooking-At-Home on #food | https://www.twitch.tv/food`
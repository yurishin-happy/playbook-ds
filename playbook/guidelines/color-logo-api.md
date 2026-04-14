# Third Party Colors & Logo Data

<!--
  Status: ESPN API is the current default.
  Primpy API access requires a valid access_token which I cannot access now.
  Until we obtain an updated token and confirm endpoint availability,
  all sports UI should fetch from ESPN's public endpoints.

  Next steps:
  Swap ESPN → Primpy as the default data source in this doc.
  -->

Live team logos, colors, and standings for any sports UI. Data comes from APIs at runtime — never hardcode team information.

---

## ESPN API (Default)

Public endpoints. No authentication required. Returns team logos, colors, and names directly in the response.

### Teams

```
https://site.api.espn.com/apis/site/v2/sports/{sport}/{league}/teams
```

| Sport | League | `{sport}/{league}` |
|---|---|---|
| NFL | National Football League | `football/nfl` |
| NBA | National Basketball Association | `basketball/nba` |
| MLB | Major League Baseball | `baseball/mlb` |
| NHL | National Hockey League | `hockey/nhl` |
| WNBA | Women's NBA | `basketball/wnba` |
| NCAA Football | College Football | `football/college-football` |
| NCAA Men's BB | College Basketball | `basketball/mens-college-basketball` |
| NCAA Women's BB | Women's College Basketball | `basketball/womens-college-basketball` |
| MLS | Major League Soccer | `soccer/usa.1` |
| Premier League | English Premier League | `soccer/eng.1` |
| La Liga | Spanish La Liga | `soccer/esp.1` |
| Serie A | Italian Serie A | `soccer/ita.1` |
| Bundesliga | German Bundesliga | `soccer/ger.1` |
| Champions League | UEFA Champions League | `soccer/uefa.champions` |
| Liga MX | Mexican Liga MX | `soccer/mex.1` |

### Scoreboard

```
https://site.api.espn.com/apis/site/v2/sports/{sport}/{league}/scoreboard
```

### Standings

```
https://site.api.espn.com/apis/site/v2/sports/{sport}/{league}/standings
```

### Response fields

| Field | Value | Example |
|---|---|---|
| `team.displayName` | Full team name | `"Denver Broncos"` |
| `team.name` | Nickname only | `"Broncos"` |
| `team.location` | City/region | `"Denver"` |
| `team.abbreviation` | Short code | `"DEN"` |
| `team.logo` | Logo URL (ready to use) | `"https://a.espncdn.com/i/teamlogos/nfl/500/scoreboard/den.png"` |
| `team.color` | Primary hex (no `#`) | `"0a2343"` |
| `team.alternateColor` | Secondary hex (no `#`) | `"fc4c02"` |

### Usage

```js
const res = await fetch(
  'https://site.api.espn.com/apis/site/v2/sports/football/nfl/teams'
);
const { sports } = await res.json();
const teams = sports[0].leagues[0].teams;

teams.forEach(({ team }) => {
  const logo = team.logo;                       // ready-to-use URL
  const primary = `#${team.color}`;             // prepend #
  const secondary = `#${team.alternateColor}`;  // prepend #
  const name = team.displayName;                // "Denver Broncos"
});
```

---

## CBS Sports Internal API (Primpy)

Internal endpoints. Requires `access_token`. Use when CBS Sports-specific team IDs or branding are needed.

### Teams + Standings

```
http://api.cbssports.com/primpy/sportsapp/standings/league/{LEAGUE}?groupBy=&seasonType=regular&seasonYear=2025&splnStandings=1&access_token=e82ec81a39c91d6ef6ea5c2cb4129449188a5973
```

Available leagues: `NBA`, `NFL`, `MLB`, `NHL`

### Response fields

| Field | Value | Example |
|---|---|---|
| `teamId` | CBS Sports team ID | `421` |
| `location` | City/region | `"Buffalo"` |
| `nickName` | Team name | `"Bills"` |
| `abbrev` | Short code | `"BUF"` |
| `colorPrimaryHex` | Primary hex (no `#`) | `"04407F"` |
| `colorSecondaryHex` | Secondary hex (no `#`) | `"C60C30"` |

### Team logos (CDN)

Primpy does not include logo URLs in the response. Construct from `teamId`:

```
https://sports.cbsimg.net/fly/images/team-logos/{teamId}.svg
```

### League logos (CDN)

```
https://sports.cbsimg.net/fly/images/league-logos/{leagueId}.svg
```

| League | leagueId |
|---|---|
| NFL | 59 |
| NBA | 54 |
| MLB | 52 |
| NHL | 60 |

### Usage

```js
const res = await fetch(
  'http://api.cbssports.com/primpy/sportsapp/standings/league/NFL' +
  '?groupBy=&seasonType=regular&seasonYear=2025&splnStandings=1' +
  '&access_token=e82ec81a39c91d6ef6ea5c2cb4129449188a5973'
);
const { data: teams } = await res.json();

teams.forEach(team => {
  const logo = `https://sports.cbsimg.net/fly/images/team-logos/${team.teamId}.svg`;
  const primary = `#${team.colorPrimaryHex}`;
  const secondary = `#${team.colorSecondaryHex}`;
  const name = `${team.location} ${team.nickName}`;
});
```

---

## Rules

- Fetch team data at runtime. Never hardcode team names, logos, or colors.
- Default to ESPN API. Switch to Primpy only when CBS Sports-specific IDs or data are required.
- Colors from both APIs omit the `#` prefix — always prepend it.
- Use team colors for accent moments only (team badges, score strips). Default UI should still use Playbook tokens (`--{mode}-text-*`, `--{mode}-surface-*`).
- ESPN API is unofficial and undocumented — endpoints may change without notice.
- Primpy `access_token` is internal. Do not expose in client-facing production code.
- For Primpy support, contact Sports Data and Feeds (`sportsdatafeeds@cbsinteractive.com`).

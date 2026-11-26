# Weather AI Agent

A small AI agent that answers questions about the **current weather** in any city. It uses an LLM hosted on [Groq](https://groq.com/) with tool calling, and gets live data from the free [Open-Meteo](https://open-meteo.com/) APIs (no API key needed for weather).

## How it works

1. The user's question is sent to the model (`openai/gpt-oss-120b` on Groq) along with a system prompt and a `get_weather` tool definition.
2. If the model decides it needs weather data, it calls `get_weather(city, country_code)`.
3. `get_weather` looks up the city with the Open-Meteo **Geocoding API**, then fetches the current temperature and weather code from the Open-Meteo **Forecast API**. Weather codes are translated into readable conditions (e.g. `3` → "Overcast").
4. The tool result is sent back to the model, which writes the final answer.
5. The loop runs for at most `MAX_STEPS` (5) rounds as a safety limit.

### Agent behaviour (system prompt)

- Reports only the city, temperature, condition and time.
- Always calls `get_weather` for current-weather questions, and always sends a two-letter ISO country code (guessing the most likely country if the user doesn't name one).
- Declines forecasts, past weather, humidity, wind and other details it doesn't have.
- Replies briefly to greetings and small talk.
- Says "City not found" when the lookup fails.

## Project structure

| File | Purpose |
| --- | --- |
| `weather_agent.py` | The agent: weather tool, system prompt and tool-calling loop |
| `test_weather.py` | Manual check of `get_weather` against a few Albanian cities |
| `example.py` | Minimal Groq chat completion example |
| `requirements.txt` | Python dependencies |

## Setup

Requires Python 3 and a Groq API key.

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

export GROQ_API_KEY="your-groq-api-key"
```

## Usage

Run the agent:

```bash
python weather_agent.py
```

The question is currently hard-coded in the `messages` list in `weather_agent.py`. Change the `user` message content to ask something else, for example:

```python
{"role": "user", "content": "What's the weather in Durrës?"}
```

Test the weather lookup on its own (no API key needed):

```bash
python test_weather.py
```

## Limitations

- Current conditions only (temperature and weather condition); no forecasts.
- Only populated places (Open-Meteo `PPL*` feature codes) are matched.
- One question per run; there is no interactive chat loop yet.

## Data attribution

- [Weather data by Open-Meteo.com](https://open-meteo.com/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- City lookup uses the [Open-Meteo Geocoding API](https://open-meteo.com/en/docs/geocoding-api), which is based on data from [GeoNames](https://www.geonames.org/), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The free Open-Meteo API is for non-commercial use. See the [Open-Meteo terms](https://open-meteo.com/en/terms) for details.

# Customisation

Below are some ways you can edit the code to tweak things to your liking.

## Default Settings
<details>
<summary>Open</summary>

To Edit the default settings, change the options in the dictionary `DEFAULT_SETTINGS` inside of `ai_story_generation_settings.py`. Below are what each setting does:

* passage length -> Changes the max length of a passage the AI can send at once. Pick between one of the presets of `200_words`, `400_words`, `600_words`, `800_words`, `1000_words`, and `no_limit`. Default is **800_words**. See [Passage Length](https://github.com/Rueberry1/CYOA_wAI/wiki/Customisation#changing-passage-lengths) below to change these values from the 5 presets.
* temperature -> How creative the AI can be. Set a value between 0 and 1. The higher the number, the more creative the AI is, at the cost of predictability. Default is **0.7**
* allow_forth_wall -> Whether or not the AI can break the forth wall and talk directly to the player. Can be set `True` or `False`. Default is **False**
* single_location_only -> Forces the story to take place completely in one location. Can be set `True` or `False`. Default is **False**
* allow_custom_choices -> Turns on or off the ability to write in your own response to the AI's passage on top of the pre-existing choices. Can be set to `True` or `False`. Default is **False**

_The settings below have not been extensively tested, and due to the nature of OpenAI's models, certain settings may not work as intended. (OpenAI puts restrictions on certain topics)_

* allow_steamy_scenes -> NSFW sections. Untested, use at your own risk. Can be set `True` or `False`. Default is **False**
* profanity_level -> How much Swearing the AI is allowed to use. Can be set to `none`, `mild`, or `allow`. Default is **none**
* violence_gore_level -> How much violence and gore the story is allowed to have. Can be set to `low`, `medium`, or `high`. Default is **low**
* romance_focus -> Changes how much focus is put on romancing other characters in the story. Can be set to `off`, `low`, `medium`, or `high`. Default is **off**
</details>

## Changing Passage Lengths
<details>
<summary>Open</summary>

To change the presets of the possible lengths of the passages, find the dictionaries in `ai_story_generation_settings.py` titled `PASSAGE_TOKEN_LIMITS` and `PASSAGE_INSTRUCTIONS`.

`PASSAGE_TOKEN_LIMITS` is the physical amount of characters the AI can send before it gets cut off. As a general rule of thumb, keep this a little bit above the actual amount of words you want the AI to send so it can't get cut off. You can use [this](https://platform.openai.com/tokenizer) website to find out how many tokens equal how many words, roughly. If you are wondering why `no_limit` has a token limit it is to ensure that the AI still has a cut off incase it decides its needs to go on forever.

`PASSAGE_INSTRUCTIONS` is what we tell the AI to inform it how many words it should be putting in each passage, at a maximum. This should be the actual number of words you want the AI to send.

**Warning**

Do not remove or change `no_limit`. It uses its own code, so does not work the same way as the other word limits, which can be changed freely
</details>

## AI Model
<details>
<summary>Open</summary>

To change the model of AI you are using, simply open `ai_story_generation_core.py` and find this section:

```
    response = client.chat.completions.create(
        model="gpt-4o-mini",
        messages=chat_history,
        max_tokens=effective_max_tokens,
        temperature=effective_temperature,
    )
```

and simply change the model inside the quotation marks ("gpt-4o-mini") and you are done!

**Warning**

Higher tier models will cost more per tokens, though still very little for a project of this scale, the rates are different. Check out all the models and their rates [here](https://developers.openai.com/api/docs/models)
</details>

## Checkpoints
<details>
<summary>Open</summary>

Quite Simply open `ai_story_generation_core.py` and find the `CHECKPOINTS` dictionary near the top of the file. Change the checkpoints to anything you like, but note that these are universal across all genres, so try to keep them general
</details>
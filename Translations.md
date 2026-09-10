Translations in bleh take advantage of Last.fm's in-built language selection. Currently, only languages supported by Last.fm are able to be translated in bleh, as the rest will not be visible.

To view current languages translated in some form, [head to this link ↗](https://last.fm/bleh?tab=text)

### Translation notes
- Do not use AI. Do not use AI. Do not use AI. Do not use AI. Do not use AI. Do not use AI. Do not use AI. Do not use AI. Do not use AI. Do not use AI. Do not use AI. Do not use AI. Do not use AI. Do not use AI. thanks :3 
- Please avoid assuming the gender of the reader if possible, not everybody goes by he/him
- If translating for português, stick to the Brazilian variant for consistency
- Leave comments if you aren't fully confident with your translation, someone else can help sometime
- Message me in the [bleh Discord](https://discord.gg/xU9KxGQpVw) if you need any context or guidance (note I won't be able to translate for you, I can help with decisions though)

### Clone this project

To begin translating, you need to make a "fork" of bleh onto your own profile so you can make changes.

![image](https://github.com/user-attachments/assets/5bd2a7ee-b0fb-4cf1-b6ad-a8f02b9f4a91)

If you already have a code editor installed and are familiar with the process of making new feature branches, committing changes, etc. then you can find instructions [here on seeing live changes ↗](https://github.com/katelyynn/bleh#development) then skip [further down this wiki ↗](#adding-a-new-language). Otherwise, the instructions below are much simpler:

#### Make a new branch
You can name this branch whatever, you just need it to make your own changes and submit them later.

![image](https://github.com/user-attachments/assets/2a7c8b90-2906-4f5f-a38e-ad62761c624e)
![image](https://github.com/user-attachments/assets/6d0aea93-b17b-45e5-bf78-c630ddb5602e)


#### Begin editing
You can now open a simple code editor in your web browser, by hitting the `<>` button, then the "Codespaces" tab.

![image](https://github.com/user-attachments/assets/9c1dcee4-7c6f-42f5-a633-ebbe7b59e8a4)

Once it finishes loading, you should be met with a file list on the left. From here, you can navigate folder by folder `fm` > `src` > `build` then double-click `trans.ts` (important, **ts** not js). If done correctly, the file should open as a new tab with a bunch of code.

#### Adding a new language
If you are adding a new language that **is supported by Last.fm** but not by bleh, you should reference the `lang_info` object at the very top of the file, it looks something like this:

![image](https://github.com/user-attachments/assets/ccb3d839-53df-4a65-a033-d66205c171a7)

Here is each language code:
| Name | Code |
| ---- | ---- |
| English | `en` |
| Deutsch | `de` |
| español | `es` |
| français | `fr` |
| italiano | `it` |
| 日本語 | `ja` |
| polski | `pl` |
| português brasileiro | `pt` |
| русский | `ru` |
| svenska | `sv` |
| Türkçe | `tr` |
| 简体中文 | `zh` |

You can use the accompanying language code to add information for said language, such as username credit for translations and last updated date.
```js
ja: {
    name: '日本語',
    by: ['username1', 'username2'],
    last_updated: '2025-05-18'
}
```

#### Updating translations for a pre-existing or new language

Translations are stored in the `trans` object. You can see the previously mentioned language codes for each entry. For example, if you wanted to add a german translation to this you would add the following line **(along with a comma on the previous and new line)**:
```diff
profile: {
-    en: 'Profile',
+    en: 'Profile',
+    de: 'Profil',
}
```

And that's it for adding new translations, apply the same to every entry you want to translate.

Please leave text in {curly brackets} untranslated - they are replaced with custom values, eg. `de: 'ich heiße {user}'` -> **ich heiße katelyn**

#### Finishing

Head to the third tab on the left (labelled "Source Control"), hit "Stage Changes", then write a message detailing your changes in the textbox.

![image](https://github.com/user-attachments/assets/1867d653-9e82-4cc7-8046-0ec0a5ae95d6)

Once you're ready hit "Commit" then "Push". When finished, head back to https://github.com/katelyynn/bleh and you will see a notice at the top of the page mentioning your new changes. Follow the buttons it displays to make a new "Pull request" that can then be reviewed by me :3 
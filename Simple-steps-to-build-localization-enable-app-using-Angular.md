1. You have to mark html tags with specific syntax according to xi18n standards define by angular. When you generate i18n file angular will look for these ids to create a message file

`  <h1 i18n="@@title">`
    `Welcome to {{ title }}!`
  `</h1>`
  `<h2 i18n="@@subTitle">`
   `Here are some links to help you start: `
  `</h2>`

2. Then you can generate i18n file using **ng xi18n --output-path translate **. It will extract the messages from the angular app and create a message file for you. According to the above command, it's saved on "translate" folder in the solution.

3. From the generated file, you can get multiple copies according to your number language requirements and add it to translate folder.

4. When you build an app for production it should generate separate folders inside dist folder. So you can switch the languages in runtime.   




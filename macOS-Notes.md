As of version `1.1.0` ("Age of Steel"), OffensiveNotion can execute on macOS! However, there are a few special considerations when running ON on a Mac. Let's review.

## Security Exceptions

If we run the raw binary `offensive_notion` from the terminal, we'll be warned about execution due to the untrusted nature of the executable.

![Screenshot_20220322_224604](https://user-images.githubusercontent.com/6811816/159632080-dcd5002e-a3e0-44db-9828-670889fd096f.png)

So to run ON in this way, you'll need to allow untrusted applications. This is done in System Preferences -> Security & Privacy. After the first attempt to run, this Preferences Pane will preload ON for potential exception. Click "Allow Anyway" to continue.

![Screenshot_20220322_225001](https://user-images.githubusercontent.com/6811816/159632546-616c1562-de4c-43df-b8f4-b5c0aa188845.png)

And even then, macOS will _still_ ask you if you want to open it.

![Screenshot_20220322_231723](https://user-images.githubusercontent.com/6811816/159635738-086378aa-0b00-4d90-9ba8-dd638d344a8e.png)

Okay, yeah, not the greatest deployment plan. But okay for testing!

But what if we actually want to deploy this thing?

## Deployment with Platypus

To make this happen, you will need a Mac. Or you'll need to virtualize one, which is [in fact possible](https://app.vagrantup.com/amarcireau/boxes/macos).

[Platypus](https://sveinbjorn.org/platypus) is a tried-and-true tool for packaging shell scripts as real-deal `.app` packages. Here's how it works:

1. Download Platypus.
2. Open it up. Platypus will also be blocked by default. Right-click->Open to actually open it.
3. Platypus has several config options. Let's start with the icon. Grab the `notion.ico` from this repository and use it for the icon field.

![Screenshot_20220322_234216](https://user-images.githubusercontent.com/6811816/159638929-cfb1c437-05d2-408f-b138-26b72fcbb028.png)

4. Platypus is designed to run shell scripts, but of course OffensiveNotion isn't one. So instead, you'll need to write a tiny script to work with ON itself. Something like:

```bash
#!/bin/zsh
./offensive_notion
```

Don't worry about pathing. We'll be bundling everything together.
5. Set the name and identifier as you'd like, and don't forget to include `offensive_notion`!

![Screenshot_20220322_235102](https://user-images.githubusercontent.com/6811816/159640171-81e53fe6-fe35-4ec4-b66a-cef806b96d91.png)

6. Hit build, and voilà!

![Screenshot_20220322_235237](https://user-images.githubusercontent.com/6811816/159640409-0765e4f1-8342-473e-8f90-47c0776b5967.png)

7. Runs with a double-click, and...

![Screenshot_20220322_235431](https://user-images.githubusercontent.com/6811816/159640704-01152932-5b42-470f-a92e-bd2a10389ad9.png)

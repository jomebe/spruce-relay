# Spruce Relay

**One player. Two turns.** Hand a short survival task to an AI copilot, then take control back. You share one Minecraft Java character and inventory. No second account or LAN session is needed.

[Watch the 20-second gameplay demo](https://github.com/jomebe/spruce-relay/releases/download/v0.4.0-beta.2/Spruce-Relay-Live.mp4) · [Download the free Windows beta](https://github.com/jomebe/spruce-relay/releases/download/v0.4.0-beta.2/Spruce-Relay-0.4.0-beta.2.zip)

![Live OpenRouter task and gameplay](live.gif)

## Start small

Try this in a disposable single-player survival world, near a tree and away from danger. Stay at the keyboard. The copilot can break blocks, use items, move into hazards or die.

1. Press **F7**, type **Gather 3 logs** and send. Use the private panel instead of server chat.
2. Watch the inventory. Switch back with **F8** to cancel the active plan. For a temporary break use **pause**, then **resume** in the same world.
3. Try **Craft a crafting table** or **Go to 10 64 20** in a safe test area. Model interpretations and routes can fail. Check the result before assigning another job.

### What the demo shows

A live OpenRouter response turned “Gather 2 more spruce logs, then craft a crafting table” into two goals. The game was paused, so we resumed the plan from F7. The controller gathered two logs, crafted four planks and finished the table in a private 26.3 test world. The 20-second edit shortens the wait. The updated engine rejects new goals at the pause menu before spending a model call. The Fabric JAR remains at 0.4.0-beta.1.

[Support the creator](https://buymeacoffee.com/donghwa707e) if you like the project. Donations are entirely optional and never unlock features. The download is free.

## Windows setup

- Minecraft Java Edition 26.3, Java 25, Fabric Loader 0.19.5 and Node.js 22 or 24 with npm. Use a dedicated, clean Fabric profile. Launch it once and close Minecraft before setup.
- Extract the release ZIP into its own writable folder. Do not use the repository source archive. For the default game folder, run **setup.cmd**. For a dedicated game directory, open Command Prompt in the extracted folder and run the following with the actual path.

      setup.cmd "D:\Games\FabricProfile"

- Setup installs pinned npm dependencies and downloads [Baritone API Fabric 1.20.0](https://github.com/cabaletta/baritone/releases/tag/v1.20.0), verifying its SHA-256. It copies the two mods to the selected profile and pairs it with this folder. It will stop if it finds conflicting versions. Do not install the old companion bridge beside it.
- Edit **.env** in the extracted folder with a text editor. Put your own [OpenRouter API key](https://openrouter.ai/keys) after OPENROUTER_API_KEY=. Keep it private. Use a dedicated key with a small spending limit. Requests may incur charges from the provider. The default model is openai/gpt-5-mini. A replacement must support structured JSON schema output.
- Run **start.cmd** and keep the terminal open. Then launch your Fabric profile. The optional control desk is at http://127.0.0.1:3947 while the engine runs. Never expose ports 3947 or 3948 to the internet.
- If the engine cannot start, check Node and your .env file. If the model rejects a request, check your provider account, model access and balance. Do not paste your key into chat or an issue.

### Privacy and limits

The key stays in your local environment and is sent to OpenRouter for authentication. Planning sends the command, recent conversation, task context and selected game state such as coordinates, inventory, health and nearby threats to OpenRouter and the selected model provider. Never enter personal information. Local activity and session records can contain world information. Never publish .env, .runtime, logs or config/relaycraft-token.txt.

Private single-player only. External servers and LAN hosting are excluded. Test on a backup, especially when two worlds share a display name. Some diagnostic messages remain in Korean. English and Korean goal text is supported by the planner prompt. The live test covers one two-step command. Other recipes, complex navigation and recovery after death are not fully verified. Full speedruns and automated enchanted netherite progression are incomplete. This beta uses Baritone for pathfinding, including information beyond the current view. No guarantee of autonomous survival.

To uninstall, close the game and the local engine. Remove spruce-relay-0.4.0-beta.1.jar and config/relaycraft-token.txt from the selected profile. Remove Baritone only if no other mod needs it. Remove the extracted folder after saving anything you need. Revoke the dedicated key in OpenRouter.

### 한국어 빠른 시작

개인용 Fabric 26.3 프로필에서 사용하세요. 게임을 종료한 뒤 ZIP 압축을 풀고 setup.cmd를 실행합니다. 별도 프로필은 위 예시처럼 게임 폴더를 지정하세요. 생성된 .env에 본인의 OpenRouter 키를 입력하고 start.cmd를 실행한 뒤 게임을 여세요. 새 싱글플레이 월드에서 F7로 “나무 3개 캐와”를 입력하고 F8로 중지합니다. 모델 사용료가 발생할 수 있으며 월드 변경과 아이템 손실이 가능합니다.

The code and documentation were created primarily by generative AI with human direction and testing. The game footage is recorded gameplay. Report reproducible bugs through GitHub Issues without private logs. Nanum Gothic license included in the mod assets. Baritone is downloaded separately from its publisher. No game files, account details or worlds are distributed.

**NOT AN OFFICIAL MINECRAFT PRODUCT. NOT APPROVED BY OR ASSOCIATED WITH MOJANG OR MICROSOFT.**

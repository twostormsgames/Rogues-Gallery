# Rogues' Gallery: online card updates

Every copy of the game reads `manifest.txt` here when it starts and downloads the card data
(`CardData/`) and card pictures (`card-art/`) that changed. This folder is written by the publish
tool in the game project (`dotnet run --project DotNet/Publish -- --push`): do not edit it by hand.

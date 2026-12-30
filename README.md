# AudioLook

Audiobook finder: source prices plus live Apple Books and LibriVox results.

## Deploy
1. Create a project at console.firebase.google.com.
2. In this folder:

       npm install -g firebase-tools
       firebase login
       firebase use --add
       firebase deploy --only hosting

## GitHub
Create an empty repository, then:

    git init
    git add .
    git commit -m "AudioLook"
    git branch -M main
    git remote add origin https://github.com/YOUR-NAME/audiolook.git
    git push -u origin main

Optional automatic deploys: `firebase init hosting:github`

Prices are typed into public/index.html. Update them when plans change.

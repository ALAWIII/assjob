# mdserver test

- time is enough to finish the project, but the language itself needs no time to finish me ;).
- tested manually using Postman.
- served on localhost:8012

## Details 

- Backend
    - database+ORM is good.
    - POST /api/docs 
        - request body: {url:"...",title:"..."}
        - response : {id:<uuid>}
    - DELETE /api/docs?id=<uuid>
    - GET /api/docs 
        - response (list of all docs) :[{id:<uuid>,title:"..."}]
    - GET /api/doc?id=<uuid>
        - query parameter id
        - response converted version of the markdown doc to html 
        - for unknown reasons it converts successfully and I can print the whole html into console, it response 200 OK without the doc html content in the body!!
            - I tried replacing all "\"" with "" but same result !!
    - GET /api/docs/search?q=<query>
        - same as before, when I want to send sections that matches the query as converted to html, it response 200 OK without the html !!!
        - tried to use text/plain or text/html same result !!
- Frontend
    - it renders the main page view, but all functionalities are not working,

## overall

- backend was somehow easy and obviouse.
- frontend is hell.

- the documentations (official website) 30%-50% outdated,messy or wrong(typos), for example using \f,\d first is for Float[32] ,second for 64bit , but to print their values in console it requires to convert all of them to 64bit and use \d.
- spent whole time consuming the source code of the language and all its associated libraries just to fix `incompatible type signature for a some functions.`
- started to read,study and experiment then apply, in parts where things starts to get weird I use perplexity AI although it doesnt have access to github at all, I downloaded/copied readme/source code examples files and feed it.
- tried to install vs-code lsp extension made by my friend SALEM alrustm , but vs-code marketplace werent able to detect it !! 
- used alwarsha from official website, Its just a text editor nothing more!

# Recommendation

- to be honest, I dont know the challenges,problems and tradeoffs was faced that forced alusus programming language developers to make incremental/respective descision that made the final language in this form.
- just general opinion.
- language is still young.
- if this language needs to be adopted in production and survive in general, it has to offer:
    1. clear philosophy,plans,blueprints,long-term architecture,goals and what problems it solves.
    2. competitive advantage.
    3. must defeat : {Rust,Zig,Mojo,Swift,Kotlin,Dart}, `I meant it literaly` or combine all their features.
    4. learn from past: no repeating same mistakes.
    5. no repeating C++/C, exposing thier libraries or wrapping them with new interface.
    6. undefined behaviour is forbidden.
    7. native compilation: all OS's/arch's `[arm,x86,RISC-V,..etc]`
    8. no fighting with silent failures(at least must panic on runtime not just for the syntax errors on compile time).
    9. memory safe,thread safe at compile time as the whole world is moving toward absolute safety.
    10. clean, clear and minimal syntax (familiar/predictable syntax is better than new unverified): not a thousand way to write same thing (alot of unneaded/redundunt keywords just to convince the compiler)!!
    11. low level control on delivery: only when needed not enforced in general.
    12. great tooling: one extendible cli tool for everything, (avoid JS/TS dellima they have npx,npm,pnpm,tsx,...etc)
    13. developers should maintain only the standard library,core components (not whole eco-system) and provide the super extendible/efficient interface for third party developers to create their own modules/libraries and share them publicly.
    14. provide lsp for popular IDE's like VS-code,Zed,Jetbrains,....etc.
- I know its very easy to start a project, but hard to re-architect it. 

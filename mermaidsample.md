# Mermaid

I like Mermaid


```mermaid
graph TD
    A[Working Tree Directory] -->|git add| B[Staging Area / Index]
    B -->|git commit| C[Git Database / Local Repository]
    C -->|git push| D[Remote Repository]
    
    D -->|git fetch| C
    D -->|git pull = fetch + merge| A
    
    C -->|git checkout| A
    C -->|git reset --soft| B
    C -->|git reset --mixed| A
    
    B -->|git reset HEAD file| A
    B -->|git restore --staged file| A
    
    A -->|git restore file| A
    A -->|git status| A
    A -->|git diff| A
    
    C -->|git log| C
    C -->|git show| C
    
    D -->|git clone| C
    
    style A fill:#e1f5ff
    style B fill:#fff4e1
    style C fill:#e1ffe1
    style D fill:#ffe1f5
```
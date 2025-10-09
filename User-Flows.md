# [Home](https://github.com/L02-Abc/lostfound-docs/wiki)
```mermaid
flowchart TD

  subgraph Auth[Login/SignUp flow]
    A1[Open app] --> A2[Choose Sign Up or Login]
    A2 --> A3[Enter university email]
    A3 --> A4[Tap Get OTP]
    A4 --> A5[System sends OTP to email]
    A5 --> A6[Enter OTP and tap Verify]
    A6 --> A7{OTP valid}
    A7 -- No --> A8[Show error and retry]
    A7 -- Yes --> A9[Create or verify account]
    A9 --> A10[Generate anonymous alias]
    A10 --> A11[Redirect to dashboard]
  end

A11 --> B1

  subgraph Sub[Subscribe to threads]
    B1[Dashboard shows building list: H1 H2 H3 H6]
    B1 --> B2[User taps Subscribe on desired buildings]
    B2 --> B3[System saves subscriptions to user profile]
    B3 --> B4[Show Subscribed indicator]
    B4 --> B5[New post created in subscribed building]
    B5 --> B6[Send push notification to subscriber]
  end

B6 --> P1

subgraph Post[Create post]
    P1[Open app dashboard] --> P2[Select building thread H1–H6]
    P2 --> P3[Tap Create Post]
    P3 --> P4[Enter item info: floor, nearest room, time found]
    P4 --> P5[Optionally upload image and add some description]
    P5 --> P6[Submit form]
    P6 --> P7{All required fields valid?}
    P7 -- No --> P8[Show validation error]
    P7 -- Yes --> P9[Save post to database with status OPEN]
    P9 --> P10[Notify all users subscribed to that building]
    P10 --> P11[Show confirmation and return to dashboard]
  end

P11 --> C1

  subgraph Claim[Claim submission]
    C1[View post detail] --> C2[Tap claim]
    C2 --> C3[Enter claim text and contact info]
    C3 --> C4[Submit claim pending]
    C4 --> C5{Other pending claims exist}
    C5 -- Yes --> C6[Set post to HAND_TO_SECURITY]
    C5 -- No --> C7[Notify reporter of new claim]
    C7 --> C8[Reporter views claims list]
    C8 --> C9[Reporter reviews details]
    C9 --> C10{Details matched?}
    C10 -- Yes --> C11[Accept claim and set post to RETURNED and notify claimer]
    C10 -- No --> C12[Reject claim and set claim to REJECTED]
    C6 --> C13[Notify admin and security]
    C11 --> C14[Close post]
    C12 --> C15[End]
  end
```

[⬅️ Back to Home](./Home)
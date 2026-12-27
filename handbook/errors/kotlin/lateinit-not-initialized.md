---
title: Kotlin used a lateinit variable before it had a value
match: 'lateinit property \w+ has not been initialized'
example: 'kotlin.UninitializedPropertyAccessException: lateinit property binding has not been initialized'
links:
  - https://kotlinlang.org/docs/properties.html#late-initialized-properties-and-variables
  - https://developer.android.com/topic/libraries/view-binding
---

## Cause
`lateinit var` is a promise: "I set this value later, but before I use it." Here, the code
used it first. The message names the variable. In Android, it often happens when code runs
before `onCreate()`, or when a callback comes back too early.

## Fix
1. Find the line that sets the value, and the line in the error that uses it. The first
   one must run before. In an Android activity, set it at the start of `onCreate()`:
   ```kotlin
   override fun onCreate(savedInstanceState: Bundle?) {
       super.onCreate(savedInstanceState)
       binding = ActivityMainBinding.inflate(layoutInflater)
       setContentView(binding.root)
   }
   ```
2. Check that you don't make a second variable by mistake. `val binding = ...` inside the
   function is a new one, and the real one stays empty.
3. If the value can be made without anything else, let Kotlin do it at the first use:
   `val database by lazy { openDatabase() }`
4. If the value may really be missing, make it nullable: `var user: User? = null`

You can ask `if (::binding.isInitialized)`, but don't put it everywhere. The code is then
just skipped, and nobody sees why.

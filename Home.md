# YAPS Goals

What is YAPS? Yaps stands for **Y**et **A**nother **P**reference **S**ystem. The motivation for YAPS comes from experience with various preference systems that have, for one reason or another, fallen short. YAPS is language and os agnostic; it provides a RESTful Api, making it accessible from just about any language and os. YAPS supports multiple paradigms; choose between client/server and individual oriented strategies. YAPS preferences are composable, and YAPS provides multiple composition strategies, including depth-wins-replace, depth-wins-merge at both the preference and key level. YAPS provides some notion of transactional change sets with associated metadata exposed to the query engine, allowing users to look up by version, date, author, etc. YAPS will support versioned schemas.

What is YAPS not? Production Ready. In fact, YAPS does not exist at all yet. 

# Design

YAPS will be authored in GO. Why? I like Go and I happen to be playing with it right now. 

YAPS will be designed around a set of interfaces for interacting with preferences. I will implement at least two backends - a key value store back end using something like redis, and a file based back end.


## Nr.8 in the Survey 
https://blog.rust-lang.org/2018/11/27/Rust-survey-2018.html#challenges
> New this year is the rising need to support GUI development, showing that Rust continues to grow not only on the server, but that people are feeling the need to stretch into application development.

## already made blogposts that mention GUI
Andre “llogiq” Bogus https://llogiq.github.io/2018/12/08/rust.html
> a workable cross-platform GUI library that abstracts over the smallest, most thrifty platform libraries (sort of like a reduced FLTK, but with the components written in and for Rust and backends for Windows, MacOS, X11, Wayland, Android, iOS, perhaps WASM?)

Jonathan Turner https://www.jonathanturner.org/2018/12/the-fallow-year.html
> Areas like GUI development need some clear direction and focus.

Amethyst https://www.amethyst.rs/blog/release-0-10/
> The editor team is building editor prototypes to evaluate different application frameworks. There is currently an Electron prototype; Azul and orbtk are being looked at as potential alternatives.

Raph Levien https://raphlinus.github.io/rust/2018/12/16/rust-2019.html
>Graphical user interfaces are a particular weak point for Rust right now, and I see the topic pop up quite a bit in Rust 2019 posts.   

https://haurchefant.fr/posts/2018/12/my-wishlist-for-rust-2019/

>There are lots of other cool GUI projects out there too. I personally feel Azul is one of the most promising, as I think WebRender is a good basis for building GUI. But there are things to be learned from Conrod, ggez, as well as wrappers for toolkits in other languages.
It’s not surprising that much of the activity on GUI in Rust has a focus on games, and I think that’s a good thing.

## current reddit posts
https://www.reddit.com/r/rust/comments/a3q7h4/a_call_for_rust_2019_roadmap_blog_posts_is_here/eb8zamk
> I guess a cross-platform native GUI library with also WebAssembly in mind, would be a good focus. And by cross-platform I mean like PC+embedded+web+mobile cross-platform :)

https://www.reddit.com/r/rust/comments/a3q7h4/a_call_for_rust_2019_roadmap_blog_posts_is_here/eb9eb9z
> I would personally love to see a better desktop GUI story. While I haven't kept up with the current state of the libraries, my impression is that they are still immature or unidiomatic, which is usually a result of most popular GUI toolkits having an OOP design that doesn't mesh well with rusts design philosophy.

## randomly asked support for gui or help to find gui crates

https://www.reddit.com/r/rust/comments/a0hijk/does_rust_have_a_working_gui_library_group/
>  I wonder if rust needs a group where some GUI experts and a few PL researchers can come together and decide how to make a Libra which is idiomatic rust and yet does only the bare minimum in the cross platform sense. Taking inspiration from how xamarin, silver (elements), sublime, gtk, qt etc do it.

https://www.reddit.com/r/rust/comments/79v994/rsx_a_gui_system_based_on_jsx/
> A while ago I was playing around with Webrender to experiment with doing a Flutter/React-type UI library. It's quite a steep challenge so I didn't get that far. I used a binding to Facebook's Yoga library to handle layout.

https://www.reddit.com/r/rust/comments/7gg7lm/what_is_currently_the_best_options_for_gui/
> What is currently the best options for GUI programming with Rust ?
I'm looking for the best option to make a gui program, but it's seems that there is multiples alternatives, i want something easy to use, what do you advise me ?

https://www.reddit.com/r/rust/comments/6qr11b/are_we_crossplatform_native_gui_yet/
> Are we cross-platform native GUI yet?
What is the current state of writing a native GUI app in Rust that could run on (at least) Windows and Linux, unmodified if possible? (I'd like to avoid electron and the like).

https://www.reddit.com/r/rust/comments/6psav3/rust_library_for_declarative_nonnative_guis/
> I was wondering what would be the Rust native means of accomplishing a complex "non-native" GUI like this one? It seems like Conrod is heading in that direction and development is very active, but there isn't a lot of documentation outside the examples.

https://www.reddit.com/r/rust/comments/6flge4/i_need_to_gui_framework/
> I need to GUI framework.
Hello here. Is there any GUI framework for Rust lang. Thanks beforehand.

https://www.reddit.com/r/rust/comments/6thjci/gui_crates_and_options/
> GUI crates and options?
Hey Rustaceans,
I was wondering, what is the current milieu around GUI libraries? What is the standard for composing GUI applications, and what tools/crates should I be looking for?

https://www.reddit.com/r/rust/comments/9uz3qn/what_is_the_best_way_to_structure_a_gtk_rust/
> What is the best way to structure a GTK Rust application (using gtk-rs) so that GTK elements can be accessed from other functions?

https://www.reddit.com/r/rust/comments/967c5d/ultralight_possible_gui_option/
> Ultralight - Possible GUI option?
I just found this Ultralight framework that seems to provide a lighter weight alternative to chromium embeddings.

### internals discussion 
https://internals.rust-lang.org/t/thoughts-on-rust-guis/

## general blogposts
Raph Levien https://raphlinus.github.io/personal/2018/05/08/ecs-ui.html

## experiments
https://github.com/victorporof/rsx-demo
    
https://github.com/jaroslaw-weber/rust-ox-ui    
https://www.reddit.com/r/rust/comments/6mtwup/ox_ui_gui_library_feedback_request/

https://www.reddit.com/r/rust/comments/7rwf5k/start_rust2018_by_making_your_first_rust_desktop/
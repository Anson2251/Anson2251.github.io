---
title: "Human in the Loop, Human on the Hook: Delegation Failure in Automated Content Moderation"
published: 2026-11-29
description: "An ENGL 192 paper on why human-in-the-loop moderation collapses into rubber-stamping, and what real accountability for automated decisions should look like."
tags: ["ENGL192", "Serious Yapping"]
category: "English"
lang: en
---

> english homework

> **Abstract.** Automated content moderation is necessary to handle massive amounts of online content, while letting AI make high-stakes decisions without human recourse leads to serious mistakes. Many platforms add "human-in-the-loop" review to fix this, but reviewers often lack the information and incentives needed to challenge automated flags, turning human oversight into simple rubber-stamping. Drawing on organizational authority theory and research on automation bias, this paper explains why conventional hybrid moderation fails to give human reviewers real control. Instead, a "human-on-the-hook" approach is proposed where reviewers selectively vouch for high-impact automated decisions under three conditions: clear evidence to reconstruct the decision, easy reversal of bad flags, and real accountability for errors.
>
> **Keywords:** content moderation, human-in-the-loop, automation bias, formal and real authority, accountability

# I. Introduction

In *AI Snake Oil*, A. Narayanan and S. Kapoor make a persuasive argument that predictive AI is "Snake Oil" as it often fails to do what it claims to do [1]. Automated content moderation is one of their central examples in Chapter 6. Because predictive models excel at predicting the past rather than understanding social context and culture, deploying them at massive scale produces over-automation, which is offloading judgment to an incapable system. Hybrid "human-in-the-loop" workflows are widely proposed as a solution, but they often only mitigate this issue. The central question is therefore not whether to automate moderation, but how to structure delegation and human oversight within that system. Framed this way, the failures that matter most are designed failures instead of raw classification errors alone.

# II. The Necessity of Automated Content Moderation

C. Sheng argues that automated content moderation is necessary for several reasons [2].

First, the scale of user-generated content exceeds the volume human moderators can handle. Sheng notes that users generated 2.5 quintillion bytes of data per day in 2018, and YouTube removed "4.18 million channels and 67 million videos in the second quarter of 2021" [2]. Expanding human moderation teams is expensive, and the nature of the work harms reviewers, who "face high stress, long hours and low pay as they continuously need to review and flag information about sexual abuses and violent crimes" [2].

Most importantly, rolling back to earlier rule-based moderation is not a good alternative. Early moderation relied on "black listing, a simple approach of creating and maintaining a dataset of objectionable textual context" [2], which can be bypassed easily in practice. Users hack static blocklists through deliberate misspellings, emojis, or ordinary phrasing that carries the same meaning.

In light of the facts above, deprecating automated content moderation is impractical and will introduce severe problems that outweigh over-automation. The idyllic era of content moderation has come to an end and irreversibly entered its industrial age.

# III. Catastrophic Over-Automation

In Chapter 2 of *AI Snake Oil*, Narayanan and Kapoor define over-automation as "when AI is used to make decisions without offering any recourse to decision subjects." [1] As an example, they cite the Dutch childcare benefits scandal, in which a system flagged roughly 30,000 parents for welfare fraud based on statistical correlations without any evidence [1]. Affected families had no way to see the evidence or appeal the decision, and in some cases the repayment demands exceeded one hundred thousand euros.

Automated content moderation shows the same failure pattern. In Chapter 6, Narayanan and Kapoor mention the case of a father whose Android phone automatically backed up medical photos of his child's swollen genitals, which were taken to send to a doctor, to Google Cloud [1]. Google's automated system flagged the images as child sexual abuse and immediately shut down his account and then referred him to the police. Even after the investigation cleared him, Google refused to reinstate his account, and he permanently lost his email, family records, phone service, and 2FA access to other online accounts [1].

Similar failures occur across social platforms. Discord wrongfully banned over 8000 users after its classifier flagged benign images, such as spreadsheets and chessboards, and in some cases the ban occurred without the human review step its design specified [3]. Language bias also exists. G. Nogara et al. evaluated Google's updated Perspective API [4] and found that the model consistently assigned higher toxicity scores to German text than to their equivalent English translations [5]. On average, four times more posts and users would be moderated when using German compared to English.

# IV. The Illusion of Final Call

As Sheng notes, by 2022 most major platforms had adopted hybrid moderation pipelines in which automated classifiers flag and filter content for human reviewers to make the final call [2]. However, placing a human at the end of the pipeline does not solve the underlying delegation problem. If it did, Narayanan and Kapoor's critique of automated moderation would not hold [1].

P. Aghion and J. Tirole's theory of authority in organizations explains why "final call" correction often becomes an illusion [6]. To answer who actually controls organizational decisions, they distinguish between formal authority, the formal right to decide, and real authority, effective control over the decision outcome. They argue that the two often diverge because effective control depends on access to information and incentives instead of formal decision rights alone [6].

In automated content moderation, human reviewers have formal authority, the right to approve a post or suspend an account, but the information on which their decisions are based is held by the system. A classifier evaluates features across "millions or billions of interrelated parameters" [2], so what reaches the reviewer is not reconstructable, but a vague flag or confidence score.

Incentive structures also matter. Under Aghion and Tirole's framework, real authority shifts toward the party which is better informed and better rewarded [6]. In high-volume moderation, performance is measured by processing throughput. Reviewers receive little reward for independent verification, as it requires extra justification and effort.

As a result, human reviewers retain only formal authority, rubber-stamping automated outputs, while the system owns the real authority. As Narayanan and Kapoor emphasize, a statistical prediction is not a good decision [1]. When reviewers lack both information and incentives to reverse the decision, solely placing a human in the loop fails to correct the model errors. Automation bias emerges.

# V. Automation Bias and Human-in-the-Loop

The information that the decisions from human moderators are grounded in is produced by the moderation system, and this causes automation bias. Automation bias is not a recent discovery about language models or predictive AI. In 2004, M.L. Cummings [7] defined it as the tendency of a human decision maker to "disregard or not search for contradictory information in light of a computer-generated solution which is accepted as correct." Drawing on two decades of aviation and military case studies, Cummings shows that automation bias grows as task complexity increases. As problems become more complex, it becomes harder for humans to judge whether a computer-generated solution is correct and how the system reaches that conclusion, and "this inability of the human to understand complex algorithms only exacerbates the tendency towards automation bias" [7].

Moderation systems are context-and-culture-blind [1], which corresponds to what Cummings calls "brittleness": the decision-making system cannot take all relevant conditions and factors into account and thus reaches a wrong conclusion [7]. Another complaint, opacity [1], is usually treated as a transparency problem with a straightforward explanation fix. However, a study [8] found that after the system made errors, users even distrust reliable aids unless they are told why the system went wrong, and that the reason boosts trust and reliance even if it is not reliable. Even when participants were told the aid made twice as many errors as they did, they relied on it more when its errors were explained [8].

Conventional human-in-the-loop workflows fail to address automation bias when reviewers see the flags under time pressure. Cummings gives the solution at that time, which is lowering the level of automation so that systems filter and display relevant information rather than recommending a single action [7]. In content moderation, however, the degree of automation is defined by content volume rather than platform preference, and therefore the automation cannot be reduced.

# VI. Why Obvious Fixes Only Mitigate

The common solutions all cluster around improving the model itself, treating classification errors and cultural disparities primarily as model-scale and dataset-coverage deficits. Under this view, the solution is straightforward, which is to expose the classifier to more context and cultural contexts at training time and scale up model capacity to represent them. But it is expensive. As the Scaling Law states, as loss falls as a power law in model size, compute and data requirements grow steeply for diminishing marginal gains in accuracy [9].

Also, models only predict the past. As Narayanan and Kapoor note, weights are frozen after training, and the content to be moderated drifts [1]. New culture, context, slang and patterns of obfuscation emerge through time. That is, a model is immediately stale at the time it gets deployed.

So human judgment has to be part of the system, and that is where the incentive turns against the design. A human decision costs more than an automated one, in salary, time, and throughput, and the platform's goal is cost per decision. The delegation therefore keeps the human share as small as it can be. For example, the reviewer verifies batches of flags rather than examining cases, and the error is paid by the user, which may be a bunch of posts or an account.

The core design question is therefore how to integrate human reviewers so that their incentives align with careful verification. A natural approach is to assign selective responsibility for high-stakes outcomes rather than treating humans as passive error-checkers. Organizations already rely on this pattern in engineering internships, where a supervisor reviews and signs off on an intern's work.

# VII. On the ... Hook?

In an engineering internship, a supervisor's signature indicates acceptance and validation, i.e. the supervisor vouches for the work. If a serious mistake occurs, the intern carries limited responsibility given their trainee role, whereas primary responsibility is carried by the supervisor for failing to review and examine the submission carefully enough. That asymmetric accountability motivates the supervisor to inspect the work proactively. It works under two conditions. First, the supervisor can verify the work, which means they have the information to verify. Second, they can refuse, as they have the incentive to do so.

If in-the-loop describes where the humans sit, on-the-hook names the obligation they owe. Translating the previous example into the field of content moderation, a human selectively vouches for the automatic decision that comes from the system. Therefore, this approach requires three conditions.

The decision must be reconstructable with the information provided. This may include the model version, the input, and the score to be recorded in a form that can be replayed. If it is a classification model, raw logits may also be included. Reconstructability is a prerequisite for independent review, and without it, reviewers revert to rubber-stamping.

The voucher must be able to reverse the decision with no more cost compared with accepting it, which gives the practical substance of the formal right Section IV described.

The voucher must bear a cost for both unwarranted approval and unwarranted rejection, which incentivizes them to reverse inappropriate decisions but approve the correct decisions. In moderation, this means that the responsibility should reach a named person or their employer, rather than a boring clause in the terms of service.

With the information and incentive given, the human moderator now has real authority, and the automated system operates as a tool supporting human judgment across large content volumes rather than dictating outcomes unchallenged.

# VIII. Limits and Conclusion

Selective vouching cannot cover every moderation decision because human review capacity remains limited. Therefore, determining which decisions require vouching in advance is itself a routing decision that must be settled before cases arrive. At first glance, automating vouching selection appears to recreate the delegation problem analyzed earlier. However, this routing layer does not need to rely on an opaque predictive model but can be governed by explicit policy rules, such as routing permanent account suspensions and irreversible content deletions. When such a routing rule fails, the error is from an inspectable policy or threshold choice rather than a black-box prediction.

Selective accountability also has clear boundaries. Because vouching targets only high-impact or ambiguous cases, it complements accurate upstream classification models. Reframing hybrid moderation around delegation, reconstructability, and real authority shows why simply inserting a human at the end of an automated pipeline fails. Moving from passive "human-in-the-loop" rubber-stamping to accountable "human-on-the-hook" oversight offers a concrete path toward automated moderation systems where human judgment carries genuine weight.

# Acknowledgment

The author would like to thank Dr. Neal for introducing academic paper writing and IEEE standards in ENGL 192 (Communication in the Engineering Profession) at the University of Waterloo, as well as for organizing the seminar and facilitating the collaborative research process. The author also thanks Andy Li and Tolu Ogunlalu for their contributions to the source research, and Gloria Yang for peer-reviewing the paper during the seminar and providing constructive suggestions.

# References

1. A. Narayanan and S. Kapoor, *AI Snake Oil: What Artificial Intelligence Can Do, What It Can't, and How to Tell the Difference*, 2024. <https://doi.org/10.2307/jj.14736606>.

2. C. Sheng, "Automated content moderation," *Geo. L. Tech. Rev.*, vol. 6, pp. 351–363, 2022.

3. J. Ofonagoro, "Discord bug wrongly banned 8,000 users over harmless images," *TechRepublic*, Jul. 9, 2026. [Online]. Available: <https://www.techrepublic.com/article/news-discord-moderation-bug-wrongful-bans/>

4. A. Lees et al., "A New Generation of Perspective API: Efficient Multilingual Character-level Transformers", arXiv e-prints <https://doi.org/10.48550/arXiv.2202.11176>., 2022.

5. G. Nogara, F. Pierri, S. Cresci, L. Luceri, P. Törnberg, and S. Giordano, "Toxic Bias: Perspective API Misreads German as More Toxic," ICWSM, vol. 19, no. 1, pp. 1346–1357, Jun. 2025. <https://doi.org/10.1609/icwsm.v19i1.35876>

6. P. Aghion and J. Tirole, "Formal and Real Authority in Organizations," J. Polit. Econ., vol. 105, no. 1, pp. 1–29, Feb. 1997. <https://doi.org/10.1086/262063>

7. M.L. Cummings, "Automation Bias in Intelligent Time Critical Decision Support Systems," *AIAA 1st Intelligent Systems Technical Conf.*, Sept. 2004, Chicago, Illinois, <https://doi.org/10.2514/6.2004-6313>

8. M. T. Dzindolet, S. A. Peterson, R. A. Pomranky, L. G. Pierce, and H. P. Beck, "The role of trust in automation reliance," Int. J. Hum.-Comput. Stud., vol. 58, no. 6, pp. 697–718, Jun. 2003, <https://doi.org/10.1016/S1071-5819(03)00038-7>.

9. J. Kaplan et al., "Scaling Laws for Neural Language Models", Jan. 2020, <https://doi.org/10.48550/arXiv.2001.08361>

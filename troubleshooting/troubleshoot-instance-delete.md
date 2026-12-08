---

copyright:
  years: 2020, 2026
lastupdated: "2026-12-08"

keywords: instance deleted, trial plan, deprecated

subcollection: secrets-manager

content-type: troubleshoot

---

{:codeblock: .codeblock}
{:screen: .screen}
{:download: .download}
{:external: target="_blank" .external}
{:faq: data-hd-content-type='faq'}
{:gif: data-image-type='gif'}
{:important: .important}
{:note: .note}
{:pre: .pre}
{:tip: .tip}
{:preview: .preview}
{:deprecated: .deprecated}
{:beta: .beta}
{:term: .term}
{:shortdesc: .shortdesc}
{:script: data-hd-video='script'}
{:support: data-reuse='support'}
{:table: .aria-labeledby="caption"}
{:troubleshoot: data-hd-content-type='troubleshoot'}
{:help: data-hd-content-type='help'}
{:tsCauses: .tsCauses}
{:tsResolve: .tsResolve}
{:tsSymptoms: .tsSymptoms}
{:video: .video}
{:step: data-tutorial-type='step'}
{:tutorial: data-hd-content-type='tutorial'}
{:api: .ph data-hd-interface='api'}
{:cli: .ph data-hd-interface='cli'}
{:ui: .ph data-hd-interface='ui'}
{:terraform: .ph data-hd-interface="terraform"}
{:curl: .ph data-hd-programlang='curl'}
{:java: .ph data-hd-programlang='java'}
{:ruby: .ph data-hd-programlang='ruby'}
{:c#: .ph data-hd-programlang='c#'}
{:objectc: .ph data-hd-programlang='Objective C'}
{:python: .ph data-hd-programlang='python'}
{:javascript: .ph data-hd-programlang='javascript'}
{:php: .ph data-hd-programlang='PHP'}
{:swift: .ph data-hd-programlang='swift'}
{:curl: .ph data-hd-programlang='curl'}
{:dotnet-standard: .ph data-hd-programlang='dotnet-standard'}
{:go: .ph data-hd-programlang='go'}
{:unity: .ph data-hd-programlang='unity'}
{:release-note: data-hd-content-type='release-note'}


# Why was my instance of {{site.data.keyword.secrets-manager_short}} deleted?
{: #troubleshoot-instance-delete}
{: troubleshoot}
{: support}


Troubleshoot why your {{site.data.keyword.secrets-manager_full}} instance was removed or deleted from your account when you try to access it.
{: shortdesc}


Your instance of {{site.data.keyword.secrets-manager_short}} is missing from your account.
{: tsSymptoms}


Your instance of the service might have been deleted for one of two reasons.
{: tsCauses}

Instances on the Trial plan are only available for 30 days. If when the trial period ends, you choose not to upgrade your plan, the instance is removed from your account.


If you were working with an instance of the service on the Trial plan that was deleted, you can restore your instance for 7 days through the [reclamation process](/docs/secrets-manager?topic=secrets-manager-mng-data#restore-instance). However, to continue working with the reclaimed instance, you must upgrade the instance to the Standard plan within 1 hour.
{: tsResolve}

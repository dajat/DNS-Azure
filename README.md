# DNS Records and Name Resolution in an Active Directory Lab

![Microsoft Active Directory and Azure](https://i.imgur.com/pU5A58S.png)

## Project overview

This lab extends an Azure-hosted Active Directory environment to demonstrate **DNS host records**, **local DNS caching**, and **CNAME aliases**. It uses Windows Server DNS Manager and a domain-joined client to observe how hostnames resolve to IP addresses.

**Skills demonstrated:** Windows Server DNS administration, Active Directory integration, hostname resolution, command-line validation, and DNS troubleshooting.

## Environment and prerequisites

| Component | Documented role |
| --- | --- |
| Azure Virtual Machines | Host the lab environment |
| Windows Server 2022 | Domain controller and DNS management |
| Domain-joined client | Tests name resolution from the client side |
| Active Directory Domain Services | Provides the domain environment |
| DNS Manager and Command Prompt | Create records and validate results |

The original tutorial follows the [Azure Active Directory deployment lab](https://github.com/dajat/configure-ad).

## DNS concepts used in the lab

| Record or concept | Role |
| --- | --- |
| **A record** | Maps a hostname to an IPv4 address |
| **CNAME record** | Creates an alias that resolves through another hostname |
| **Forward lookup zone** | Resolves names to record data, including IP addresses |
| **Reverse lookup zone** | Resolves IP addresses to names using PTR records, when configured |
| **DNS resolver cache** | Temporarily retains DNS responses on the client |

## Lab walkthrough

### 1. Create a host A record

![Creating an A record in Windows Server DNS](https://imgur.com/Vq7LKbz.png)

The original lab opened **Server Manager → Tools → DNS**, expanded the domain's **Forward Lookup Zones**, and examined existing records.

It then created a new host record named **`mainframe`** and associated it with the domain controller's private IP address from Azure.

**Validation from the original walkthrough:** Client-1 used `ping mainframe` and received responses. A successful ping can support a connectivity check, but name resolution is best confirmed independently with `nslookup`.

For a repeatable check:

```powershell
nslookup mainframe
ping mainframe
```

### 2. Explore DNS caching on the client

![Changing a DNS record and examining cached resolution](https://imgur.com/kMJS8WN.png)

The historical exercise changed the `mainframe` A record to `8.8.8.8`, then compared how the Windows client resolved that name before and after clearing its DNS cache.

The original notes mention `ipconfig /all`; **that command lists interface and DNS configuration, not the cached DNS response records**. To inspect cached DNS entries, Windows provides:

```powershell
ipconfig /displaydns
```

To clear the client resolver cache and query the name again:

```powershell
ipconfig /flushdns
nslookup mainframe
```

**Important interpretation:** Caching and query results can differ depending on DNS server selection and cache expiration. A failed or successful ping by itself does not prove which DNS record was returned.

> **Lab safety:** `8.8.8.8` was an illustrative test value in the original documentation, not the correct address for the domain controller. Restore the intended private IP after an experiment. Never modify real domain records to an unrelated address for demonstration.

### 3. Create and test a CNAME alias

![Creating a CNAME alias in DNS Manager](https://imgur.com/Ke92Fd6.png)

The lab used DNS Manager to create a **CNAME (Alias)** record under a forward lookup zone.

A CNAME points the alias name to a **target hostname**, not directly to an IP address. The original notes describe a test alias named `search` pointing toward another website/host, but do not provide the full target DNS record in the README.

Validate an alias with:

```powershell
nslookup search
```

An alias can then resolve to the address associated with its target host, subject to normal DNS lookup and caching behavior.

## Verification checklist

| Check | Expected evidence | Documented in the original lab |
| --- | --- | --- |
| New A record | `mainframe` resolves to the configured IPv4 address | Created and tested from Client-1 |
| DNS record update | Lookup reflects updated record after relevant caches expire or are cleared | Change and cache-flush exercise described |
| CNAME alias | Alias resolves through its target hostname | Alias creation and lookup test described |

The original README includes screenshots and a narrative but not exported DNS zones, complete query transcripts, or a reproducible automation script.

## Troubleshooting lessons

- Check which DNS server the client is querying before attributing failures to the record itself.
- Use `nslookup` to diagnose name resolution and `ping` to assess reachability as separate checks.
- Confirm whether an old result comes from a client cache, a DNS server cache, or an unchanged record.
- Preserve the original A record and reverse any deliberate test changes.

**Historical context:** This README documents a past Windows Server / Azure exercise. Use a dedicated authorized lab for new DNS experiments.

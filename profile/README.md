<h1 align="center">VMN - ORG</h1>
<p align="center"><strong>Human memory is a single point of failure.</strong></p>

<p align="center">
  <img src="./assets/vmn.png" width="480" alt="The four divisions of VergissMeinNicht — Körper above, Gehirn and Nerv on either side, Seele below">
</p>

**VergissMeinNicht (VMN)** is a self-hosted system for shared memory. Members of a workspace keep lists, places, procedures, equipment records and reminders together. Access depends on each member’s role.

Consider the water filter. The equipment record identifies the model. The procedure explains how to replace it. The maintenance log records the last change. A reminder establishes when the matter requires attention again.

The employee who knew all of this may now take leave.

## Division of responsibilities

<table>
  <tr>
    <td align="center" width="120"><img src="./assets/koerper.png" width="96" alt=""></td>
    <td><strong>Körper · Body</strong><br>
    Defines the contracts the components share. Maintains the architecture and deployment definitions, verifies which versions work together and coordinates releases.</td>
  </tr>
  <tr>
    <td align="center"><img src="./assets/gehirn.png" width="96" alt=""></td>
    <td><strong>Gehirn · Brain</strong><br>
    Runs the application core. It authenticates users, checks permissions, handles device approvals and runs scheduled work. It exposes the API and the Model Context Protocol (MCP) interface.</td>
  </tr>
  <tr>
    <td align="center"><img src="./assets/seele.png" width="96" alt=""></td>
    <td><strong>Seele · Soul</strong><br>
    Stores account and workspace records in SQLite. It runs inside Gehirn and handles database migrations, backups and recovery.</td>
  </tr>
  <tr>
    <td align="center"><img src="./assets/nerv.png" width="96" alt=""></td>
    <td><strong>Nerv · Nerve</strong><br>
    Provides the web app, installable progressive web app and clients for Android TV and Fire TV. It presents records and sends requests to Gehirn.</td>
  </tr>
</table>

---

<p align="center"><sub>VMN - ORG &nbsp; / &nbsp; VergissMeinNicht &nbsp; / &nbsp; Private development</sub></p>

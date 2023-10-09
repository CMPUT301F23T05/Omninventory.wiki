# CRC Cards

## Item
<table>
  <thead>
    <tr>
      <th>Responsibilities</th>
      <th>Collaborators</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Store a Date of purchase/acquisition</td>
      <td></td>
    </tr>
|Store a brief description||
|---|---|
|Store a make||
|---|---|
|Store a model||
|---|---|
|Store a serial number (if applicable)||
|---|---|
|Store an estimated value||
|---|---|
|Store a comment||


## ItemActivity

|Responsibilities|Collaborators|
|---|---|
|Display the list of Items taken from ItemList (which is stored in ItemListManager)|ItemListManager|
|---|---|
|Display a button that allows the user to add an Item in the list|ItemEditActivity|
|---|---|
|Display a button that allows the user to view/edit an Item in the list|ItemEditActivity|
|---|---|
|Display a button that allows the user to delete an Item in the list|ItemListManager|

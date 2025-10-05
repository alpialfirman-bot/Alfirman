# Alfirman
 <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>RANDOM</title>
    <link rel="stylesheet" href="latihan.css">
    <style>

        h
    </style>
</head>
<body>
    <h1 align="center">ALFIRMAN</h1>
    <p align="center">
    <button type="name">NAME</button>
    <input type="name">
    <BR></BR>
    <button type="login">EMAIL</button>
    <input type="EMAIL">
    </p>
    <p align="center"> 
    <button type="golongan_darah">JENIS KELAMIN</button>
    <label for="laki-laki"> 
    laki-laki <input type="radio" name="jenis_kelamin" value="laki-laki" id="laki-laki">
    </label>     
    <label for="prempuan">
    prempuan <input type="radio" name="jenis_kelamin" value="prempuan" id="prempuan"> </label>
    </p>
    <p align="center"> tinggi badan : <meter value="183" max="200"></meter> 183 cm</p>
    <p align="center">
    tangggal lahir : <input type="date">
    <br></br>
    <button type="login">LOGIN</button>
    </p>
    <P align="center">
    <video src="video_1.mp4" controls width="300px"></video>
    <video src="video_2.mp4" controls width="300px"></video>
    <img src="img_1.jpg" controls width="300px">
    </P>
    <p align="center"><textarea name="" id="" cols="50" rows="8">hallo, perkenalkan nama saya Alfirman, saya berasal dari provinsi kalimanatan barat, kabupaten sintang, saya anak bungsu dari 4 saudara, umur saya 17 tahun, tinggi saya 183, hobi saya olahraga apapun yg manghasilin keringgat </textarea></p>
    <p align="center"> jurusan :
        <select name="" id="">
            <option value="">teknik informatika</option>
            <option value="" selected>sistem informasi</option>
            <option value="">teknik komputer</option>
            <option value="">teknologi informasi</option>
        </select>
    </p>
    <p align="center">hobi alfirman :
        <label for="joging">
        <input type="checkbox" id="joging"> joging </label> 
        <label for="berenang">
        <input type="checkbox" id="berenang"> berenang </label>
        <label for="nyanyi"> 
        <input type="checkbox" id="nyanyi"> nyanyi </label>
        <label for="gym">
        <input type="checkbox" id="gym"> gym</label>
    </p>
    <p align="center"><progress></progress></p>
    <table border="1" cellpadding="10" align="center">
        <tr>
            <th rowspan="2">No.</th>
            <th rowspan="2">nama</th>
            <th rowspan="2">tanggal lahir</th>
            <th rowspan="2">nik</th>
            <th  rowspan="2">alamat</th>
        </tr>
        <tr></tr>
        <tr>
            <td>1.</td>
            <td>Alfirman</td>
            <td>24-08-2008</td>
            <td>00000000000000</td>
            <td>jl. Dharma putra</td>
        </tr>
    </table>
            <fieldset>
            <legend>DATA PESERTA</legend>
            <P> nama : <input type="text"></P>
            <P> alamat : <input type="text"></P>
        </fieldset>
        <fieldset>
            <legend>paket pembelajaran </legend>
            <p><input type="radio" id="paket_pembelajaran" name="paket_pembelajaran">CSS</p>
            <p><input type="radio" id="paket_pembelajaran" name="paket_pembelajaran">HTML</p>
            <p><input type="radio" id="paket_pembelajaran" name="paket_pembelajaran">JS</p>
            <p><input type="radio" id="paket_pembelajaran" name="paket_pembelajaran">PYTHON</p>
        </fieldset>
        <p align="center"><button type="submit">kirim data</button></p>
</body>
</html>

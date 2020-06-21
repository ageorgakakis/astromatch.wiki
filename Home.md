# Open issues with astromatch. 

## 1. currently priorND definition is inconsistence with prior ones. Should we keep both?

## 2. BKGpdf definition is also inconsistent with orginal BKGpdf

## 3. lr and core had to be changed at various places to allow N-D priors. T

## 4. BKGPdf and priorND classes look very similar. Should they be joined? 

## 5. There is an issue with MOC in astromatch: 
I am getting an unexpected beahviour in astromatch when providing a moc. I have an X-ray catalogue (attached) and a moc (attached) but when

xcat = Catalogue(
    "point_like_sources.fits",
    name='ERO',
    id_col='ID_SRC',
    coord_cols=['RA_CORR', 'DEC_CORR'],
    poserr_cols=['RADEC_TERR'],
    poserr_type='circle',
    area="053102_moc.fits"
)

print(xcat.save())

I get 379 columns instead of 267, ie the catalogue has not been filtered. I have checked that the catalogue is actually
filtered in the function

    def _self_apply_moc(self):
        if self.moc is not None:
            self=self.apply_moc(self.moc)
            print(self)

but somehow this function does not update self.



following on the previous email, my quick fix is the following:

    def _self_apply_moc(self):
        if self.moc is not None:
            new = self.apply_moc(self.moc)
            self.ids = new.ids
            self.coords = new.coords
            self.poserr = new.poserr



